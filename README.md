# JDK-8365196: a Windows kernel bug that loses vector registers

On some recent Windows machines, a Java program that uses vector instructions (processor instructions that work on
several numbers at once) can crash, or compute wrong numbers without any error, although its own code is correct.
The cause is a bug in Windows itself. Sometimes the processor stops a program in the middle of an instruction, for
example because it touched memory it may not touch; that's a *hardware exception*. Windows lets the program deal with
it and carry on. On the affected versions, part of what the program was holding in the processor
(the registers used for vector math) can then come back as zero. The JVM (the Java virtual machine, the program that runs
Java code) takes hardware exceptions and carries on from them all the time, so on an
affected machine any Java code that keeps data in those registers can be hit.

Oracle and SAP had been seeing this for months as a flaky test: one that fails once in a while for no visible reason.
I found a way to make it fail on demand and followed it into the Windows kernel, the core of the operating system. My
first complete design detected the affected kernels and protected compiled code only there. I gave that up for a
change to HotSpot, the JVM of OpenJDK (the open-source Java implementation), that makes the kernel's behaviour irrelevant. It's one commit on branch
[`JDK-8365196-notrap`](https://github.com/Auties00/jdk/tree/JDK-8365196-notrap) of my fork of the JDK.

> [!IMPORTANT]
> Affected: Windows 11 24H2 and 25H2 and Windows Server 2025.
> Updating fixes Windows 11. On Server 2025 the fix ships switched off: switch it on with a registry setting, or run
> Java with `-XX:UseAVX=2 -XX:MaxVectorSize=16`. [If you're affected today](#if-youre-affected-today) has the exact
> kernel versions.

## The original report

[JDK-8365196](https://bugs.openjdk.org/browse/JDK-8365196), the issue in OpenJDK's bug tracker with Oracle's analysis
in its comments, was titled "[Windows] EPYC 9J14 AVX vector corruption during polling-page safepoint handling". The
EPYC 9J14 is an AMD server processor used in Oracle's cloud.

Tests such as `compiler/runtime/Test7196199.java`, run with `-XX:+SafepointALot`, occasionally produced wrong results
on Windows Server 2025 machines, and never on Windows Server 2022. (`SafepointALot` is a testing option that makes
the JVM pause its threads far more often than normal; `-XX:+Name` switches a JVM option on, `-XX:-Name` off.) By the
time I looked:

- the issue had more than 165 sightings in Oracle's CI (the machines that run the JDK's tests automatically), and SAP
  had been seeing it since March 2026;
- two other issues were closed as duplicates of it: JDK-8381720, wrong values from the Vector API (Java's library
  for vector math) in about 0.4% of runs, and JDK-8375123, a Windows-only failure in a test of loops C2
  vectorizes by itself, with no Vector API involved;
- `Test7196199` was problem-listed, OpenJDK's way of saying "known to fail, don't block on it".

The engineers on the issue had found the vector values intact just before the exception, and suspected Windows of
resuming "with zeros"; the working hypothesis was that it was "definitely not a HotSpot bug". They were right, but
a 0.4% flake gives little to go on. The issue was open at medium priority, and no fix was planned.

## What the report's title means

### Registers, and the wide ones

A CPU doesn't compute on memory directly. It loads values into *registers*, a small set of named slots inside the
processor, computes on them, and stores the results back.

On x64 (Intel and AMD) there are 16 general purpose registers (`rax`, `rbx`, ..., `r15`) that hold one 64-bit integer
or pointer each. A second bank of registers does *floating point* (numbers with a fractional part: a `float` is 32 bits, a `double` 64) and *vector* work. One vector instruction adds eight pairs
of floats instead of one pair. Each
value packed in a vector register is called a *lane*.

The vector registers grew over the years. Each step was an *extension* of the instruction set with its own name; a
processor has every step up to some point, so an older or cheaper one stops at AVX2.

| Name | Width | Came with |
|---|---|---|
| xmm0 to xmm15 | 128 bits | SSE |
| ymm0 to ymm15 | 256 bits | AVX and AVX2 |
| zmm0 to zmm15 | 512 bits | AVX-512 |

These are names for the same registers: xmm0 is the low half of ymm0, which is the low half of zmm0. AVX-512 also added sixteen
more registers, 16 to 31, in all three widths (xmm16, ymm16, zmm16, ...), and the *opmask* registers, k0 to k7. The
next figure draws all 32 registers and eight opmasks, coloured by extension. The strip below them cuts one
register into sixteen lanes of one float each, with lane 0, the lowest 32 bits, at the right.

<img src="docs/images/vector-lanes.svg" alt="The 32 vector registers and eight opmasks, coloured by extension; one register in lanes." width="800">

An opmask holds one bit per lane and says which lanes an instruction should touch. In the next figure, the add
happens only in lanes whose mask bit is 1.

<img src="docs/images/masked-add.svg" alt="A masked add: lanes with mask bit 1 hold the sum." width="800">

### The JVM, C1 and C2

A Java program is shipped as *bytecode*, compact instructions for an imaginary machine. The JVM first *interprets*
it, one instruction at a time. That's slow, so the JVM watches which methods run often and compiles them to machine
code while the program runs. That's the *JIT* (just-in-time) compiler. HotSpot has two:

- **C1** compiles quickly and doesn't optimise much.
- **C2** compiles slowly and optimises hard. It decides which values live in which registers (*register allocation*),
  turns suitable loops into vector code (*auto-vectorization*), and compiles the Vector API, which lets Java code ask
  for vector operations explicitly.

In a loop C2 has compiled, important values often sit in vector registers for the whole loop.

### Safepoints and trapping polls

A running JVM regularly needs every thread to stop at a known, safe point: for example to collect garbage. That's a *safepoint*. A thread in compiled code can't
be stopped at any random instruction, because the JVM needs to know exactly where every value is at that moment. So
C2 places *safepoint polls* at chosen points, for example inside every long-running loop, and records next to each
one a map of where the values still in use are. The part that says which registers hold object pointers is the *oop
map* ("oop" is HotSpot's word for an object pointer).

The poll has to be almost free, because it runs constantly. Memory is handed out in blocks called *pages* (4,096
bytes each), and the operating system can mark a page readable or not. If a program reads a page that isn't readable,
the CPU refuses: that's a *fault*, the hardware exception for a bad memory access (Windows calls it an *access
violation*). HotSpot makes the poll a single read from one page it
sets aside for this, the *polling page*:

1. Normally the page is readable and the read does nothing.
2. When the JVM wants threads to stop, it makes the page unreadable.
3. The next poll faults, and control goes to the kernel.
4. The kernel calls a function HotSpot registered for this, its *exception handler*. The handler sees that the
   faulting instruction was a poll, changes the address the thread will resume at to a small piece of JVM code (a
   *stub*), and tells the kernel to continue the thread.
5. The stub waits for the safepoint to be over and jumps back into the loop.

In the figure's timeline of those steps, the program runs above the dashed line (*user mode*) and the kernel below it (*kernel mode*). The bottom row follows the thread's registers: the kernel saves them at the fault, holds them through the shaded stretch, and loads them back at the resume.

<img src="docs/images/poll-round-trip.svg" alt="Timeline of a trapping poll: fault, handler, resume; the kernel saves the registers and reloads them." width="800">

An exception the program carries on from like this is a *resumed* exception, and that round
trip of the registers through the kernel is where this bug happens. A hardware exception taken by compiled code is called a *trap*, and a place that can take one a *trap site*.

## My email to hotspot-compiler-dev

I ran into the same thing from the other side: a personal project of mine leans hard on the Vector API and needs
AVX-512 to work reliably on Windows. I reproduced it on GitHub Actions runners: the virtual machines (VMs) GitHub
lends out to build and test code, here running Windows Server 2025. GitHub hands out whatever machine is free, so
the processors vary from run to run.

The reproducer is one small Java program, `Repro.java`. For a fixed time it calls a method that converts a row of
pixels with a Vector API loop, computes every result a second time without vectors, and counts the results that
differ.

A testing feature of C2 made it fail on demand: its *stress modes* shuffle where it places instructions, and
`-XX:StressSeed` picks one shuffle. Some seeds produce a compiled loop that keeps a value across the poll in a
register this bug can zero.

On 16 November 2026 I wrote to the hotspot-compiler-dev mailing list. This is how the email started:

> I've been investigating JDK-8365196 and found a deterministic reproducer on GitHub Actions "windows-latest" runners
> with AVX-512. In one failing C2 compilation, the loop keeps an object reference in "xmm19" across its safepoint
> poll. When the loop reads the register again, it gets zero and faults on the subsequent store. On JDK 28 EA with
> default flags, the reproducer instead completes with incorrect results.

With three such seeds on Temurin 26.0.2.1+1 (a build of OpenJDK), the program crashed in 18 of 18 runs, on six machines with three different processors (an Intel Xeon
8573C, AMD EPYC 9V45 and 9V74).

The pointer was in a vector register because of spilling. When C2 runs short of general purpose registers it has to move
(*spill*) some values elsewhere, and an option called `UseFPUForSpilling` lets it park pointers and integers in
vector registers. The oop map at the poll said `{rbx=Oop r13=Oop xmm6=Oop xmm19=Oop}`: an object pointer lived in xmm19 across it. Nothing in the loop wrote xmm19, yet after the poll the loop read
it back as 0 and used it as an address.

The figure follows xmm19 across the poll and the store that used it. One instruction copies the register into `rbx`, and the
next stores to the address `rbx + rbp + 0x10` (square brackets mean "the memory at this address"). That came to
`0xd0`, or 208 (`0x` marks hexadecimal, base 16), where nothing is mapped, and the JVM crashed.

<img src="docs/images/zeroed-pointer-store.svg" alt="xmm19 holds an object pointer before the poll and zero after it; the store through it lands at address 0xd0." width="800">

"Incorrect results" is the same loss without the crash. The JDK 28 build I tested (28-ea+24, an early-access build
of the next release) had `UseFPUForSpilling` off on these machines. Only the loop's numbers sat in vector registers
there, so zeroing one gave a wrong pixel: about 1,500 wrong results in 1.42 million calls, with no error at all.

The email went on with what I'd ruled out, here with the counts from my runs:

| What I tried | Result | What it told me |
|---|---|---|
| Epsilon, a garbage collector that never collects, with `SafepointALot` | still crashed (8 of 9 runs) | garbage collection isn't needed |
| Epsilon and nothing forcing safepoints | never failed (0 of 9) | safepoints are needed |
| Linux on an EPYC 9V45, with the same compiled loop and the same oop map | never failed | same code, same register, different operating system |
| an EPYC 7763, a processor with AVX2 but not AVX-512 | never failed | AVX-512 only (which was wrong) |
| `-XX:UseAVX=2`, which stops the JVM from using AVX-512, on the machines that crashed | never failed (0 of 18) | an easy workaround (also wrong) |

The email also had a result I couldn't explain. A small C program did what the JVM does: it faulted on a page,
caught the fault in a handler, changed `rip` (the register that holds the
address of the next instruction) and continued. Across millions of traps it never lost a register, and the email
said so:

> There appears to be an additional condition in the JVM reproducer that the standalone probe doesn't exercise.

I asked whether to track this under JDK-8365196 and offered to work on a
fix.

## Where the registers go

I went looking for the additional condition myself, in the stretch between the fault and the resume, which
belongs to the kernel.

### How Windows delivers an exception

Every thread has a *stack*: a region of memory where each function call keeps its local values and the address it
should return to, in a block called its *frame*. The stack grows toward lower addresses, and the register `rsp`, the
stack pointer, marks where the used part ends. Everything below `rsp` is free space, which still holds old data: when a
function returns, its values stay where they were until something else overwrites them.

When Windows delivers an exception to a program, three things happen:

1. The kernel saves all of the thread's registers and writes a copy of them onto the thread's own stack, in the free
   space below `rsp`.
2. It calls the program's handler with a pointer to the copy. The handler can look at the copy and change it; HotSpot
   only changes `rip`.
3. When the handler answers "continue execution", the kernel loads every register back from the copy and the thread
   runs on.

The copy has two parts. The **CONTEXT** is a fixed structure with `rip`, the general purpose registers and the low
128 bits of xmm0-15; it's always written in full. The **XSAVE area** (after the CPU instruction `XSAVE`) is a block whose size depends on the processor and holds everything wider. I'll say *the copy* for
both together, and call a copy that leaves registers out a *short* copy.

The XSAVE area doesn't have to hold every wide register. It starts, at its lowest address, with a 64-byte *header* that lists the kinds of register it holds. The header's first 16 bytes are two 8-byte fields: `XSTATE_BV` lists the kinds that hold data, and `XCOMP_BV` the kinds the area has room for.

The next figure has higher addresses at the top. The kernel puts the area (red, one block per kind of register) below `rsp` and the CONTEXT (green) below the area. The header is the block outlined in blue at the bottom of the area, with its two fields enlarged at the right. The hatched strip under `rsp` is padding, which makes the area start at a multiple of 64.

<img src="docs/images/exception-stack.svg" alt="The stack at an exception: below rsp the XSAVE area with its header at the lowest address, then the CONTEXT." width="800">

At the resume the kernel reloads only what the copy holds: any kind the header doesn't list restarts at zero. So every register that lives
only in the XSAVE area depends on that header being right. I'll call those registers *losable state*: everything red in the next
figure, which is all of it except the low 128 bits of registers 0 to 15.

<img src="docs/images/register-bank.svg" alt="The vector registers and opmasks: all losable except the low 128 bits of registers 0 to 15." width="800">

### The copy comes back short

I built an instrumented JDK that recorded the registers just before each C2 loop poll and, in the handler, compared
them with the copy the kernel delivered and with what the CPU still held. On Server 2025 VMs with AVX-512, 1,953 of
129,004 poll traps got a short copy. Across these runs and the C reproducer further down, a short copy looked like
this:

| Part of the state | In the short copy? | Still in the CPU while the handler runs? |
|---|---|---|
| low 128 bits of xmm0-15 (in the CONTEXT) | yes, exact (in all 1,953) | yes |
| upper bits of ymm0-15 and zmm0-15 | no | no: Windows clears them on the way to the handler |
| registers 16 to 31 and the opmasks | no | yes, until the kernel reloads every register from the copy |

To see whose bug it is, I ran one JVM build, and so the same compiled code, on the same CPU model (EPYC 9V74) under
both operating systems. Under Server 2022, 0 of 930 poll traps got a short copy; under Server 2025, 4,454 of 5,619. This was a Windows bug that the JVM
only triggers.

The obvious fix was to repair the copy in the handler, since the CPU still held registers 16 to 31. Windows has an
API for that, `SetXStateFeaturesMask`, but in more than ten thousand short copies it changed nothing: a copy written
without the AVX-512 registers has no bytes where they could go. So something decided the layout before the handler
ran.

### A header the kernel didn't write

Next I watched an unmodified JVM. The JVM can load a small library written in C at startup (an *agent*). Mine
registered its own exception handler ahead of HotSpot's, wrote down the copy the kernel delivered for every access
violation, header included, and then let HotSpot's handler deal with the fault as usual.

Each kind of register is a *component* with a bit number, and a set of components is written as one number with
those bits set, in hexadecimal, where each digit stands for four bits. The XSAVE area holds four
components: the upper halves of ymm0-15 (bit 2, AVX), the opmasks (bit 5), the upper halves of zmm0-15 (bit 6) and
zmm16-31 (bit 7). Together they make `0xe4`.

The header's two fields are 64-bit numbers used as such sets. The top bit of `XCOMP_BV`, bit 63 (the leading `8` of sixteen hexadecimal digits), says
the area is in the *compacted* format, where only the listed components are stored, one after the other.

I ran the reproducer with the agent on Server 2025 runners with AVX-512. On four of them, the agent recorded 6,330
access violations in total before the JVM crashed, and their `XCOMP_BV` took only two values. 6,319 copies had `0x80000000000000e4`, compacted with all four
components, which is what the kernel writes; they were complete. The other 11 had `0x8000000000000000`, compacted
with no component (and an `XSTATE_BV` of 0); they were short.

On each of the four machines, one short copy was delivered for the write through the
zeroed pointer from my email.

The kernel never writes the value they carried, `0x8000000000000000`, as a header. As a `double`, that's `-0.0`, a zero with the sign bit set. As a Java
`long`, it's `Long.MIN_VALUE`. A JVM's stack contains both routinely. I'll call it the *empty header*.

The figure lays three values of `XCOMP_BV` out bit by bit. The kernel's header and the empty header are the two values the agent recorded. The *AVX-only header*, `0x8000000000000004`, is the empty header with the AVX bit set too: with it the kernel copies the AVX component only. The bar under each row is the XSAVE area that value describes: a piece is solid where its component is listed and dashed where it's left out. The two grey columns are xmm and x87 (the older floating point registers), which the CONTEXT carries.

<img src="docs/images/xcomp-bv-bits.svg" alt="XCOMP_BV bit by bit: the kernel's header, the empty header and the AVX-only header." width="800">

### What build 26100 does with it

Windows identifies its kernel generation by a *build* number: Server 2022 is build 20348, and Server 2025 is build
26100, the same generation as Windows 11 24H2 and 25H2. Each monthly update adds a *revision* after a dot, as in
26100.7920.

Microsoft publishes its kernel, `ntoskrnl.exe`, and its *symbols* (the names of the kernel's functions) on a public
*symbol server*. I downloaded the kernels of GitHub's Server 2022
and Server 2025 runners and read the machine code that writes the copy in a disassembler, a tool that turns machine
code back into readable instructions. `KiDispatchException`, the
function that delivers exceptions, copies the wide registers to the stack through a routine called
`RtlpCopyXStateChunk`, and the difference was in that routine.

In Server 2022, the routine first clears the header at the destination, then fills it in. On build 26100 it does
this:

1. Before writing anything, it *reads* the first 16 bytes that are already at the destination, where the header's
   `XSTATE_BV` and `XCOMP_BV` go.
2. It takes them for a compacted header if both pass a test:
   - the `XCOMP_BV` bytes have the compacted-format bit (bit 63) set and name only components the machine has;
   - the `XSTATE_BV` bytes name only components the `XCOMP_BV` bytes name too. Zero names none, so it always passes.
3. If it accepted them, it leaves them in place and copies only the components they list.

That makes sense for callers that prepare the destination themselves. But when the kernel delivers an exception, the
destination is a piece of the thread's stack, and it holds whatever the thread left there earlier: *stale* bytes. The next figure
shows the same stretch of stack at three moments. Follow the two outlined slots: a call writes `-0.0`
and a zero there, it returns and leaves them, and the exception's header lands exactly on them.

<img src="docs/images/stale-slot-on-stack.svg" alt="The same stack at three moments: a call leaves two values where the header later goes." width="800">

The next one puts Server 2022 (left) and build 26100 (right) side by side. Both start
from the stale bytes in the box at the top: the empty header where `XCOMP_BV` goes and zero where `XSTATE_BV` goes. Look first at the enlarged header in each half: Server 2022 overwrites it,
build 26100 leaves it as found. The three rows follow from that: the CPU at the fault, the copy on the stack, the
thread after the resume.

<img src="docs/images/stale-header-copy.svg" alt="Server 2022 overwrites the stale header and copies every register; build 26100 leaves it as found and copies nothing." width="800">

This explained the failed repair and the clean Server 2022 runs, and two things that had puzzled me:

- **The C probe never failed**, presumably because its stack never had a header-like value at that spot: addresses
  and small integers have the top bit clear, so they never claim the compacted format.
- **The failures depended on the compiled code and the seed** because both decide the two things that have to
  coincide: a header-like value at that spot of the stack, and a value kept across the trap in a register the copy
  leaves out.

I never pinned down which of HotSpot's functions leaves the value there. I also
couldn't examine the machines where Oracle and SAP saw the original failures, so I can't prove they hit this: they
reported the same symptom on the same Windows release.

### A 100% reproducer in C

`native/xstate_stale_header.c` fills 32,768 bytes below the stack
pointer with a chosen 64-bit pattern, loads known values into the vector registers, reads a page it isn't allowed to
read, records the copy in its handler, continues, and compares the registers. Faults that got a short copy, at 1,000
per pattern on each VM:

| Stack filled with | Server 2025 (11 VMs, all with AVX-512) | Server 2022 (6 VMs) |
|---|---|---|
| zeros, `0x1111111111111111` or all ones (controls that can't pass for a header) | 0 of 11,000 each | 0 of 6,000 each |
| the empty header | 11,000 of 11,000 | 0 of 6,000 |
| the AVX-only header | 11,000 of 11,000 | 0 of 6,000 |

## The bug is bigger than the report

With the mechanism known, "AVX-512 registers lost at safepoint polls on Windows Server 2025" was too narrow in every part.

- **AVX2 machines lose state too.** With a stale empty header the copy drops the AVX component too. Four AVX2-only
  machines (EPYC 7763) with Server 2025 lost the upper halves of their ymm registers in 4,000 of 4,000 faults of the
  native reproducer. So both "AVX-512 only" and "`UseAVX=2` is a workaround" from my email's table were wrong. Those
  clean runs were luck: on AVX-512 machines running Server 2025, `Test7196199` later failed 14 of 60 runs
  with `-XX:UseAVX=2`.
- **Every resumed exception is exposed.** They all go through the same kernel code; polls are the most frequent.
- **Windows 11 is affected too.** Windows 11 24H2 and 25H2 run the same build 26100 kernel.
- **Arm64 is affected too.** The kernels of build 26100 for Arm64 (64-bit Arm, the other processor family Windows runs
  on) have the same routine and lose the Arm equivalent, the state of a vector extension called SVE.
- **Other programs are affected too.** Any program that handles an exception and continues, with AVX state in use and an
  unlucky value on its stack, can be hit.

## Microsoft's fix, and who has it

Microsoft has a fix: in newer kernels, the code that delivers the exception writes the kernel's own header to the
destination before the copy, so nothing stale can be read. Microsoft ships many changes behind a *feature flag*: the
new code is in the kernel, but a switch decides at boot whether the new or the old code runs. This fix arrived that
way, as feature number 58474193 (`Feature_Servicing_ExceptionDispatchUninitializedUserXStateHeaderFix`).

To say which kernels lose state, I surveyed 2,039 x64 kernels from Microsoft's symbol server and its other
downloads, and sorted them into four classes by what their delivery function and copy routine do:

- **not affected**: the routine never reads the stale header;
- **affected**: it reads it, and the kernel has no fix, so state is lost;
- **gated**: the fix is there, behind the feature switch, so state is lost while the switch is off;
- **fixed**: the fix is unconditional.

The figure puts the revisions of build 26100 on one axis; the box zooms into the first 10,000. Windows 11 kernels
turn from affected to gated at 26100.6725 and to fixed at 26100.7920. Server 2025 followed the same revisions until
December 2025 and stopped at 26100.7462, still gated; since January 2026 its updates are
numbered from 26100.32230, and every one I examined is gated too.

<img src="docs/images/kernel-revision-axis.svg" alt="Revisions of build 26100 for Windows 11 and Server 2025, coloured by class; Server 2025 jumps to 32230 and stays gated." width="800">

## The first design: detect the affected kernels

### Branching polls worked, but cost too much everywhere

While still hunting for the cause I had written a patch that avoided the trap: compiled loop polls tested a flag in
the thread's data (HotSpot calls it the *polling word*) and jumped to the safepoint code if it was set, so the
registers never went through the kernel. I compared it with the unpatched JDK on Server 2025 runners with AVX-512.
Cells are failed runs out of runs made:

| Build | Reproducer, default options | Reproducer, `UseFPUForSpilling` on | `Test7196199` |
|---|---|---|---|
| unpatched | 6 of 60 | 14 of 60 | 8 of 80 |
| loop polls branch instead of trapping | 0 of 240 | 0 of 240 | 0 of 320 |

Loop polls weren't the only traps, and covering the others the same way was expensive. The next most common
trap is the *implicit null check*: instead of testing `if (x == null)` before reading a field of `x`, C2 just reads,
and lets a null `x` fault. Turning every one of those into a real test cost 4% to 13% on several benchmarks of
Renaissance, a standard suite of JVM workloads, and up to 36% on code that mostly makes calls. The bug was in some
kernels and not others, and it seemed wrong to make every Windows machine pay that.

### Detect, then scrub

The design became to **detect the affected kernels and protect compiled code only there.** The protection was a
*scrub*: before each risky trap, compiled code zeroed one byte of stack, the one where the kernel would look for the
compacted-format bit of `XCOMP_BV`. Without that bit, stale bytes there can't pass for a header.

### The self-test

The first thing I tried was a *self-test*: at startup, fill a stretch of stack with the empty header, load a ymm
register, fault on purpose, resume, and see whether the register survived. It agreed with the C reproducer on 29 of
29 VMs. But it's a deliberate fault in every fresh JVM on every Windows machine, affected or not.

### The version table

The next idea was to decide from the kernel version, with a table of known kernels built from the survey. The
version numbers had problems of their own:

- **The number Windows reports isn't the kernel's.** A Server 2022 runner reports OS build 20348.5870 and runs kernel 20348.5866, so the JVM had to read the version of `ntoskrnl.exe` itself.
- **The table ages.** Every monthly update brings revisions the JVM has never seen, and judging them by position ("newer than the fix, so fixed") is a guess: the kernel on GitHub's Server 2025 runners, 26100.33828, has a far higher revision than the first fixed Windows 11 kernel, 26100.7920, and is still gated.
- **The running kernel can change without a reboot.** Windows *hotpatches* replace functions of the running kernel.
  None of the 34 hotpatch images I examined touches these routines.

### The container that reports another kernel's version

A CI job running the JVM inside Windows containers found a worse problem with the version table.

A *container* packages a program with its own copy of the files of an operating system (the *image*), so that it runs
the same everywhere. Windows has two kinds:

- **Process isolation** (the default of Docker, the usual container tool, on Windows Server). The container has no kernel of its own: its processes run on the kernel of the *host*, the machine the container runs on. But everything they see on disk, including the kernel file, comes from the image, and Microsoft supports running an older image on a newer host this way.
- **Hyper-V isolation** (Hyper-V is Windows' built-in virtual machine software). Each container runs in a small virtual machine with its own kernel, booted from the image, so the files should match the running kernel; I didn't test this.

In the CI job, a Windows Server 2022 image ran process-isolated on a Server 2025 runner: the left half of the
figure. The JVM read the kernel version from the image's file, 20348.5873, while its faults went to the host's
kernel, 26100.33828. The right half is Hyper-V isolation.

<img src="docs/images/container-kernels.svg" alt="The JVM in a process-isolated container reads the image's kernel version while its faults go to the host's kernel." width="800">

The JVM logged "Windows build 20348: keeps the state", left the scrub off, and the reproducer counted about
11,600 wrong results per run.

### The switch you can't read

That left the gated kernels, where the feature switch decides, whatever the version. Windows has an
undocumented API to query features, `RtlQueryFeatureConfiguration`, so I asked it about the fix's feature. On every
machine, affected or not, it answered "not found". I took that to mean the kernel uses a built-in default, which
was wrong.

To check, I booted Windows installation images in virtual machines and ran the native reproducer on each. On the same gated kernel, the state was kept in the installer's minimal environment (Windows
PE), and lost on a full installation.

The difference was one entry in the registry, Windows' configuration database. A fresh Windows Server 2025
installation contains a feature override: an entry named 1150694031 under `FeatureManagement\Overrides`, with
`EnabledState = 1`. The name stands for the fix's feature number (the registry doesn't store feature numbers as they
are), and an `EnabledState` of 1 means disabled, 2 means enabled. So the switch existed, and the query
API's "not found" had told me nothing. Windows PE has no overrides at all, so it kept the state. I changed
only that entry, rebooted, and ran the reproducer again:

| Gated kernel | No override entry | Override disables the fix (`EnabledState` = 1) | Override enables the fix (`EnabledState` = 2) |
|---|---|---|---|
| Server 2025, 26100.32230 | keeps state (Windows PE, or entry deleted) | **loses state (as shipped)** | keeps state |
| Windows 11 25H2, 26100.7171 | **keeps state (as shipped)** | loses state | keeps state |

Server 2025 ships Microsoft's fix disabled. **Whether a gated machine is safe depends on an
undocumented registry entry, for a feature whose state the query API won't report.** The JVM could read that entry
itself, but it's an undocumented key named by a scrambled feature number, and in a process-isolated container it
sees the image's registry instead of the host's.

### The scrub was fragile too

The scrub had to hit the exact byte where the kernel reads `XCOMP_BV`: `rsp` at the fault minus the size of the
XSAVE area, moved down to a multiple of 64. The size can't always be worked out from the components the processor
reports (an x64 program under Windows' emulator on Arm gets 1,616 bytes where they add up to 320), so the JVM had to
prove it at startup with deliberate faults, as in the self-test I had dropped.

Reviewing the build, I also found two scrubs that didn't run: C2 had moved one after the trap it was meant to
protect, and the other sat on a path the program never takes. That build still produced thousands
of wrong results.

### Dropping detection

By then, compiled code was correct only if every input of the design was right for the machine it ran on, and when
one was wrong the bug was back without any sign. On 25 November 2026 I dropped all of it. I wanted a fix that gives the same correct result on every
kernel, with nothing to detect. I kept only the test that makes the bug happen on demand, now
`TestExceptionXStateLoss`.

## The fix: the no-trap rule

The kernel can only lose state when the JVM resumes a thread from a hardware exception. It can only hurt if, at
that moment, the thread has something it still needs in a losable register. The fix makes sure that never happens,
on any kernel.

**The no-trap rule: while losable state is live, compiled code takes no hardware exception that the JVM resumes.**

"Live" is a compiler term: a value is live at a point if the code may still read it later, and *dead* if it won't.

On the left of the figure is a loop that handles eight `double`s per iteration (`a[i..i+7]`). On the right each
register has a bar from the line that writes it to the last line that reads it. At the poll, the dashed line, zmm1 is live, zmm2 is dead, and rax is live but can't be lost. Only zmm1
forces this poll to stop trapping.

<img src="docs/images/live-across-poll.svg" alt="Three registers as bars from write to last read across a poll: one losable and live, one losable and dead, one safe." width="800">

That also deals with the cost that sent me to detection, since most trap sites have no live losable register.

Compiled Java code can have something in a losable register at a resumed exception in five cases:

- C2's loop polls;
- C2's implicit null checks;
- C1's traps: polls, null checks and integer divisions by zero;
- floating point exceptions that *native code* (code that isn't Java, such as a C library) switches on before
  calling into Java;
- page errors: reads or writes of memory that turns out to be unavailable.

The fix removes every one but the page error, which it can only contain.

C2 decides the form of each poll and null check after register allocation, when it knows which value is in which
register at every instruction. A *debug build* of the JVM (one with extra self-checks) verifies the result at every
compilation.

Arm64 with SVE and x64 with APX (a new Intel extension, off by default) have losable registers of their own and
get the same treatment.

My fork adds the option `AvoidLosableStateAtTraps`, on by default on Windows. I'll call it "the mode". HotSpot calls
it a *diagnostic* option, one meant for JVM developers and locked by default, so turning it off ("mode off") takes a second
flag that unlocks it:

```bat
java -XX:+UnlockDiagnosticVMOptions -XX:-AvoidLosableStateAtTraps ...
```

The whole change is one commit, [`8dd99d3be`](https://github.com/Auties00/jdk/commit/8dd99d3be1203e6469db01221a2f4b0b2ba4c54d),
of 3 December 2026: about 3,200 lines in HotSpot and 2,900 lines of tests.

### Loop polls become a branch

This is the patch from before the detection design, applied only where a losable register is live; other polls keep
trapping. On x64, where `r15` points to the JVM's data for the current thread:

```asm
; trapping poll
mov  reg, [r15 + polling page]    ; load the address of the polling page
test eax, [reg]                   ; read from it (the result is ignored): faults when a safepoint is due

; branch poll
test byte [r15 + polling word], 1 ; test the thread's polling word
jnz  stub                         ; an ordinary jump when a safepoint is due
```

The stub saves every vector register itself, as ordinary code, waits for the safepoint, restores them and returns,
so the registers never go through the kernel.

The stub returns to the instruction after the poll, never to the `test`, because of thread suspension. A debugger can ask the JVM to *suspend* (pause) a thread through JVMTI, the interface debuggers and profilers use, and the JVM delivers the request by setting the thread's polling word. A thread in the middle of certain JVMTI operations can't be suspended until its operation is over. Its poll jumps to the stub, the stub returns at once, and the word stays set. The operation only ends in code the thread runs after the poll.

The top line of the figure is that word, still set. On the left the stub returns to the `test`, which finds the word set and jumps to the stub again, forever. On the right it returns past the poll, and the loop runs on.

<img src="docs/images/branch-poll-return.svg" alt="A stub that returns to the poll loops forever while the polling word stays set; one that returns past it runs on." width="800">

OpenJDK's `ThreadStateTest2` hit this: with the stub returning to the `test`, it hung in 125 of 126 runs on AVX-512 machines, and in none of 90 on AVX2-only ones.

### Null checks become explicit only where needed

An implicit null check becomes an explicit test and branch only when the code that runs after the fault still reads
a losable register:

```asm
; implicit: the read itself is the check
mov  eax, [reg + offset]    ; faults if reg is null

; explicit
test reg, reg
jz   null_path
mov  eax, [reg + offset]
```

A faulting null check is never resumed at the access. HotSpot's handler continues the thread at the *null path*, the
code C2 prepared for "this was null". So a register that is merely live across the access doesn't count; only one the null path reads does. The null path does one of two things:

- it throws the exception inside the compiled method, where a `catch` or `finally` block may read the method's
  values;
- it stops running the compiled method and lets the interpreter carry on. C2 calls that an *uncommon trap* (no
  hardware exception, despite the name).

For every uncommon trap C2 writes down which register or stack slot holds each value the interpreter needs. I'll
call that list the *record*: the interpreter reads a register only if the record lists it.

The figure shows the same null check twice. At the left of each half is the record, one line per value. The boxes
are the eight lanes of ymm1, with the upper half left of the thick bar. In the top half the record doesn't list ymm1:
the `mov` faults, the kernel may zero the upper half, and nobody reads it. In the bottom half the record lists ymm1,
so the check becomes a test and a jump.

<img src="docs/images/nullcheck-liveness.svg" alt="The same null check twice: implicit where the record doesn't list ymm1, explicit where it does." width="800">

The most common null path is an uncommon trap that only throws the `NullPointerException` out of the method. For
that the interpreter needs almost none of the method's values, and C2 already trims the record accordingly: it names
no vector, so the check stays implicit and free.

This didn't hold for one common case. Every Vector API access to a *memory segment* (Java's API for memory
outside the *heap*, where Java objects live) goes through a small method with a null check and a `finally` block,
which C2 copies into the loop (*inlines*). Unmodified C2 assumes a `catch` or `finally` might read anything, so the
record listed every vector of the loop and the check would have been explicit on every iteration. With the mode, C2
keeps only what those blocks can read, and the check is implicit again.

### Floating point exceptions

The CPU has a control register for floating point, MXCSR. It decides how results are rounded and which floating
point errors, such as a division by zero, raise a hardware exception instead of producing infinity or NaN ("not a
number"). Java's rules fix both: results round to the nearest value and no error traps, so `1.0 / 0.0` is infinity.
I'll call that setting the *standard MXCSR*. If compiled Java code runs with an exception switched on, the
error traps. HotSpot's Windows handler resets MXCSR and resumes the instruction through the kernel, and on an
affected kernel that resume can lose vector state like any other.

The figure lays MXCSR out bit by bit. Each kind of error has its own bit, and a 1 means that error doesn't trap, so
switching an exception on clears a bit. The top row is the standard setting; in the bottom row native
code has switched the division-by-zero exception on (the bit boxed in red). The bits over the blue bracket
are the *control bits*, which set how the processor computes; the grey ones only record which errors have happened.

<img src="docs/images/mxcsr-bits.svg" alt="MXCSR bit by bit: the standard value, and the same register with the divide-by-zero exception switched on." width="800">

Java calls native code through JNI, its old native interface, or FFM, the newer Foreign Function & Memory API. Such
a call is a *downcall*, and the native code can return from it with an exception still on.

The first version of the fix set MXCSR back to the standard value in three places: after every downcall, after every
callback into a JVMTI agent, and at every call from native code back into Java. Doing it after downcalls was most of
the fix's measured cost: plain FFM downcalls got 2% to 7% slower, and *critical* ones, a faster kind that skips the JVM's bookkeeping before and after a
native call, 7% to 22%.

A conversation about FFM with GPT 6.2 Astra, on Ultra reasoning, made me look again. Native code that returns with different control bits is already broken. Both x64 *calling conventions* (the rules for how one function calls another: one
for Windows, one for Linux and macOS) require a function to return with the control bits it was called with, unless
changing them is its documented purpose. HotSpot's own Windows handler says so in a comment: "On Windows, the mxcsr
control bits are non-volatile across calls". HotSpot treats a violation as the native code's bug: `-Xcheck:jni`
reads MXCSR after JNI calls and ordinary FFM downcalls and prints a warning that starts "MXCSR changed by native JNI code", and
`-XX:+RestoreMXCSROnJNICalls`, off by default, restores it. Critical downcalls get neither.

I stopped resetting MXCSR after downcalls and JVMTI callbacks, so there HotSpot behaves exactly as before my
change, and the cost on FFM downcalls is gone. I didn't add a warning for when a floating point error traps in Java
code either: it would only appear after the vector state may already be lost, and the native code that causes it is
already breaking the calling convention.

The figure follows one thread through a plain downcall, a JVMTI agent callback, and a downcall whose native code calls back into Java before it returns, in the first version of the fix (top) and in the final one (bottom). A blue mark is a place where the fix loads the standard MXCSR, and a dashed outline is a load I removed. The load at the start of the Java callback is the only one left.

<img src="docs/images/mxcsr-loads-dropped.svg" alt="Where the fix loads the standard MXCSR, in its first version and in the final one." width="800">

The load at a call from native code into Java stays, because native code that makes such a call has broken no rule. It may switch an exception on for its own work and, while it's on, call into
Java through FFM (an *upcall*). On Linux and macOS the upcall stub
already saves the caller's MXCSR, loads the standard one and restores the caller's on return; on Windows it didn't,
and with the mode it does.

The next figure follows one upcall. Each bar shows which errors trap at that moment, without the mode and with it. The native code switches the divide-by-zero exception on (the diamond) and later calls into Java, which computes `1.0 / 0.0`. Without the mode the exception is still on there (the red dot), and the division traps. With the mode the two thick ticks are the stub's load and restore, so the division gives infinity (the green dot) and the native code gets its setting back.

<img src="docs/images/mxcsr-at-boundaries.svg" alt="One upcall: without the mode the error in Java traps; with it the stub loads the standard MXCSR and restores the caller's on return." width="800">

### C1: keep xmm16-31 empty at traps

C1 doesn't emit wide vector code: it only keeps single floats and doubles in vector registers. In xmm0-15 those sit
in the low 128 bits, which the CONTEXT always carries. But on AVX-512 machines C1 also uses xmm16-31, which are
losable whole. Its loop polls branch, like C2's. Its other traps are implicit null checks and integer divisions.
After such a fault the method itself may run on, in a `catch` block or in the interpreter. Where it can, C1 treats
the faulting instruction the way it already treats a call: it moves every value in xmm16-31 to the stack before the
instruction and reloads it after.

### The traps that were already safe

I went through every other place HotSpot can take a hardware exception on x64: the poll a method makes before it
returns, integer divisions in C2, the stack check on method entry, Java calls, the routines that copy memory, and the
interpreter. None resumes compiled code with losable state live. HotSpot's own C++ code is also compiled
without AVX, so it only uses the low 128 bits of xmm0-15.

## Page errors: the trap that can't be avoided

For the page error the no-trap rule can't be kept: the exception is taken, and resumed, with losable state live.
The mode guarantees instead that a zeroed register can't send a read or write anywhere it couldn't have gone
before.

### The window

Java code can read memory outside the heap, for example a *mapped file*: a file the operating system shows as a range
of memory and reads from disk as the program touches it. If the disk goes away, the read faults (Windows calls it a
*page error*), and nothing can tell whether a read will fault except doing it. I'll call such reads and writes *raw
accesses*.

HotSpot doesn't throw at once: the handler skips the access, marks an `InternalError` as pending, and lets the
compiled code run on until the next poll or call into the JVM, where the error is thrown. In a long loop that can be
a thousand iterations later. I'll call that stretch *the window*.

The three bars under the figure's loop are what it holds while it runs on: a losable register, a general purpose register and the result of the failed read. HotSpot has always accepted the last, a garbage result the loop computes with until the error is thrown; an affected kernel adds the losable register that may be zero. The red arrow, an iteration that uses the zero as an address or to decide a write, is what the mode has to prevent.

<img src="docs/images/unsafe-window.svg" alt="A loop after a page error: it runs on with a garbage result and possibly zeroed registers until the next poll throws." width="800">

HotSpot's handler only carries on after a page error if the compiler marked the method as containing raw accesses;
anywhere else in compiled code the JVM stops with a crash report, so nothing runs on with zeroed registers. C1 and C2
set the mark when they compile a *scalar* raw read or write, one that moves a single value. Java code makes those
through `MemorySegment`, `ByteBuffer` or `Unsafe`, an internal class for direct memory access. The Vector API's own segment reads and writes don't set the mark. So the
window exists only in a *marked method*, and it matters only where such a method also has vector code.

### Four ways to go wrong

Java checks every array index against the array's length before using it, and throws if it's outside: a *bounds
check*. Unmodified HotSpot let a zeroed register redirect a read or write in four ways:

**The pointer in the wrong place.** With `UseFPUForSpilling`, the option from my email, C2 can park an object
pointer, or an address in *native memory* (memory outside the heap), in xmm16-31. If a page error zeroes that
register, the next access through it goes to address `0 + offset`. Fix: in marked methods, integers and pointers are
never parked in xmm16-31.

**The index computed twice.** When a value is cheap to compute, the register allocator may compute it again where
it's used instead of keeping it in a register. In the next figure the index is a float minus one, and the float sits in a
losable register: 5.0 gives 4, which passes the bounds check; a page error zeroes the float; the store computes the
index again, gets -1, and nobody checks that. Fix: the allocator no longer recomputes a value from an input in a losable register.

<img src="docs/images/index-computed-twice.svg" alt="An index passes its check as 4, is computed again as -1 after a page error, and the store lands outside the array." width="800">

**The mask zeroed.** The Vector API can store each lane to a different array index (a *scatter*) after computing a
mask of the lanes whose index is out of bounds. A zeroed mask says none is. Fix: the rule for checks, below.

**The lane numbers zeroed.** A masked load or store near the end of an array may only touch the lanes that still
fit. To check that, the code compares a vector of lane numbers with the number of elements left. The next figure has eight lanes and five elements left, lane 0 on the left. Its left half is the healthy store, lanes 5 to 7 left unwritten. In its right half a page error has zeroed the upper half of the vector: lanes 4 to 7
all claim to be lane 0, which always fits, and a store that should have thrown
`IndexOutOfBoundsException`, or been cut short, writes past the end. Fix: the rule for checks again.

<img src="docs/images/lane-numbers-zeroed.svg" alt="With zeroed lane numbers every lane passes its check and the store overruns." width="800">

### The rule for checks

The zeroed mask and the zeroed lane numbers are one problem. In both, a mask or vector sits in a losable register
across a raw access, and afterwards an instruction uses it to decide what the program may do. I'll call such an
instruction a *check*. There are two kinds:

- a test of a mask: `anyTrue` asks whether any lane's bit is set, `allTrue` whether all are;
- a call or return that hands the mask or vector to code outside the compiled method, which may test it there (the
  "callee" of the figure below).

An instruction that only computes another mask or vector from it isn't a check, and neither is a store that writes it to memory as data.

**The rule for checks: in a marked method, a mask or vector that sits in a losable register across a raw access never
reaches a check afterwards, either directly or through masks and vectors computed from it.**

For a mask that will be tested, C2
copies the mask's bits into a general purpose register before the raw access (the instruction is `kmov`); no page
error can zero that register, and the test reads it. Any other mask or vector that could reach a check is made again
after the access, right in front of the check: recomputed, or reloaded from a copy saved on the stack.

A load or store that takes its mask without testing it first isn't a check either. The Vector API only skips the test when the access fits in bounds even with every lane on, so a zeroed mask can only make it touch fewer lanes.

In the figure the red dashed line is one raw access, and the shaded column holds the checks: the `anyTrue` test, and the call or return. Each of the three bands starts with the compare that computes a mask in k1 and follows it across the access: unmodified HotSpot at the top, the rule in the middle, and at the bottom a masked store that takes its mask untested.

<img src="docs/images/check-flow.svg" alt="One raw access, three cases: without the rule, with it, and an untested masked store." width="800">

## Testing the fix

### The on-demand test

The fix comes with tests for jtreg, OpenJDK's test harness; the most important is `TestExceptionXStateLoss`. A
native call plants the stale header value on the
stack. The test then keeps eight vectors filled with `-0.0` in registers across loop polls and across a null check
whose pointer is null once every 64 calls. `-0.0` has one bit set, the sign bit, and a lane the kernel zeroes has
none. At the end the test combines all lanes with a bitwise AND: the sign bit survives only if no lane was lost.

Since the MXCSR reset after downcalls and JVMTI callbacks is gone, I removed or cut down the two tests that
checked it; `TestMXCSRRestore` now checks only the upcall.

I ran it on GitHub's runners on an earlier version of the fix's commit, with three builds: the unpatched JDK, and my fork with the mode off and on. Cells are failed runs out of runs made, per
machine: five variants of the test, one per garbage collector, twice each.

| Windows | Machine | Unpatched | Mode off | Mode on |
|---|---|---|---|---|
| Server 2025 | each of 3 x EPYC 7763 (AVX2 only) | 10 of 10 | 10 of 10 | 0 of 10 |
| Server 2025 | Xeon 8573C (AVX-512) | 10 of 10 | 10 of 10 | 0 of 10 |
| Server 2022 | EPYC 9V45 | 0 of 10 | 0 of 10 | 0 of 10 |

Without the mode, 25% to 73% of the calls in a run returned a wrong value; with it, none. The C1 version
of the test needs xmm16-31, so it can only fail on the Xeon: there, 2,716 of 5,807 calls were wrong in one run with
the mode off, and none with it on.

`Repro.java` ran in the same jobs, with seven combinations of seed and options per build. On the Xeon the unpatched
JDK crashed with two seeds and returned 5 wrong results in 3.2 million calls with a third; with the mode all seven
were correct. 

### A real page error

I tested the page error with a real one: a file mapped from a virtual disk that is then detached. Each
iteration of the test's loop reads from the mapped file, then does a masked store into another segment. The first
128 iterations run normally. The next read takes the page error, and from there on the store's mask includes a lane
outside the segment, so its bounds check must throw: a correct loop stops after 128 stores.

The figure puts the two runs on one axis of stores done. On Server 2025 without the mode, the loop did all 256: the
zeroed register had made the check pass, and the last 128 wrote outside the segment. With the mode on
it stopped at 128.

<img src="docs/images/page-error-store-count.svg" alt="Stores done by the loop: 256 without the mode, 128 with it." width="800">

Failed runs out of runs made:

| Windows | Machine | Without the mode | Mode on |
|---|---|---|---|
| Server 2025 | each EPYC 7763 (AVX2 only) | 3 of 3 | 0 of 2 |
| Server 2025 | Xeon 8573C | 3 of 3 | 0 of 2 |
| Server 2025 | Xeon 8573C, compiled for AVX-512 (masks in opmask registers) | 3 of 3 | 0 of 2 |
| Server 2022 | EPYC 9V45, by default and compiled for AVX-512 | 0 of 6 | 0 of 4 |

### Other kernels

GitHub only offers one affected kernel, so a separate workflow boots others in virtual machines, x64 and emulated
Arm64 with SVE, and runs the same on-demand check there as a plain program, on an earlier build of the branch. Cells
are failed launches out of launches made, x64 and Arm64 together. None of these machines comes with an override
entry; where the table names one, the workflow wrote it:

| Kernel | Registry override | Loses state? | Mode off or unpatched | Mode on |
|---|---|---|---|---|
| 26100.1742 (affected) | none | yes | 8 of 8 | 0 of 4 |
| Windows 11 25H2, 26100.7171 (gated) | `EnabledState` = 1: fix disabled | yes | 8 of 8 | 0 of 4 |
| Windows 11 25H2, 26100.7171 (gated) | `EnabledState` = 2: fix enabled | no | 0 of 8 | 0 of 4 |

### OpenJDK's own tests

OpenJDK sorts its tests into numbered *tiers*: tier 1 is the basic set, and each higher tier adds more tests. On the
final commit I ran the test workflow OpenJDK ships for GitHub Actions. It builds the JDK for every platform and runs
tier 1 on Linux and Windows, x64 and Arm64. Every build and test job that got a runner passed, 81 in all; one macOS
build never got a runner. One Windows x64 job needed a second attempt: `StressStackOverflow`, a test that overflows
the stack on purpose, crashed once and passed when the job ran again. On the version before I dropped the MXCSR
loads after downcalls, I also ran the next two tiers, which add about 7,000 tests each, on Windows x64, Windows Arm64
and Linux x64, with the mode on in all 43 Windows x64 jobs, 27 of which ran on AVX-512 machines. 28 tests failed.
Each of them either fails on the unpatched JDK too, or passed ten times out of ten when I repeated it, with the fix
and without.

### The gather with two copies of its index

A *gather* loads each lane from a different index, so its bounds check tests a whole vector of indexes. The dangerous
case has two copies of that vector, one read by the check and one read by the load. If a page error zeroes the
check's copy, the zeroed lanes look like index 0, which is always in bounds, while the load still uses the real
indexes. The rule for checks covers this, but no test reached it until I got the allocator to make the two copies.
The test's loop makes them like this:

1. It calls `Math.sin` in each iteration. C2 treats a call as overwriting every vector register, so it keeps the
   index vector on the stack: the *stack copy*.
2. Each iteration loads the vector into a register: the *register copy*.
3. The raw read takes the page error, and the bounds check reads the register copy.
4. The loop loads fourteen other vectors (thirty in the 512-bit version), which take every register, so the gather
   loads the stack copy again.

`TestGatherIndexCopies` takes its page error from the same detached virtual disk. Until the
faulting iteration the gather reads a 64-element array, where the index in the last lane, 60, is in range. From then
on it reads a 32-element array, where 60 isn't, so the check must throw before anything is gathered. To tell a wrong read from a right one, the 32-element array
holds 1000 plus the position and the 64-element array 2000 plus the position.

The figure shows the faulting iteration of the 256-bit version, time running downward, the stack copy on the left and the register copy on the right. Follow the last lane, 60, at the right end: the check reads the half-zeroed register and tests 0, then the
gather reads 60 from the reload. The JVM puts a few bytes of bookkeeping in front of every array, its *array header* (hatched in the strip at the bottom), here as wide as four elements, and the 64-element array sits right after
the 32-element one. So index 60 passes the 32 elements and the next header and lands on element 24 of the 64-element array, the cell outlined in red.

<img src="docs/images/gather-two-copies.svg" alt="The check reads a half-zeroed register copy of the indexes; the gather reloads the intact copy and reads past the array." width="800">

Failed runs out of runs made, on Server 2025:

| Vectors | Machines | Without the mode or unpatched | Mode on |
|---|---|---|---|
| 256-bit (AVX2) | EPYC 7763, EPYC 9V74 | 21 of 21 | 0 of 12 |
| 512-bit (AVX-512) | EPYC 9V45, EPYC 9V74, Xeon 6973P-C | 35 of 35 | 0 of 15 |

Every failure was a real read past the array: the lane came back with a number like 2024, from the next
array, never with 1000, which is what index 0 would have loaded. The test covers a check that
reads the upper bits of a ymm or zmm register; I couldn't steer the allocator to an opmask or to xmm16-31, which
fall under the same rule.

### Windows Arm64

OpenJDK's test workflow kept failing 7 to 9 of about 2,700 class library tests on Windows Arm64: the JVM aborted
inside C2, on a self-check that no block of code comes out larger than C2 estimated. When the instruction a poll can stop at comes right after a call, C2 puts a *no-op*, an instruction that does nothing, between them, so that the poll's address is never the call's return address. A trapping poll starts by loading the page's address, so the instruction that can fault never comes right after a call. A branch poll's first instruction is the test itself, which can. For calls into small runtime routines, C2's size estimate didn't count the no-op, so with branch polls a block could come out larger than estimated. I made the estimate count it for those calls too.

## What it costs

Most code pays nothing. In the Renaissance `scrabble` benchmark, which has no vector code of its own, the mode
changed 0 of 823 implicit null checks and 0 of 125 loop polls.

For code that does use vectors I wrote a small benchmark for each change and ran them with JMH, the standard Java
micro-benchmark harness, on earlier builds of the branch, on ten VMs in five groups by processor and operating system. I averaged the VMs of a group into a *group mean*. Each number is the change in time per
operation with the mode on, against the same build with the mode off, so positive means slower. Each bar in the figure runs from the lowest group mean to the highest.

The two shaded bands in the figure come from two control benchmarks whose compiled code is identical with the mode
on or off, so any change they show is noise. The narrow band (-3% to +1%) is how far their group means moved, the
wide one (-7% to +4%) how far single VMs did. I count a range as noise when it stays inside the wide band. The part of a bar inside that band is grey, and the part outside is coloured by what I know about it.

<img src="docs/images/cost-ranges.svg" alt="Each benchmark's range as a bar against the two bands of the controls." width="800">

Under the chart's heading "Noise, or unexplained":

- **Renaissance as a whole** landed between 5% faster and 3% slower; its runs scatter by 3% to 5% without any
  change.
- **FFM upcalls** got 1% to 4% slower as group means, inside the wide band. The stub now saves and loads MXCSR; on
  AMD that is 2 to 3 ns of an upcall that takes 35 to 60 ns.
- **`unsafeWithLiveMask`** (a mask live across raw accesses) got 6% slower on the EPYC 7763, the hatched end of its bar. Its
  compiled loop was instruction for instruction the same with the mode on and off, only at different addresses.
- **Four other Vector API benchmarks** end outside the controls on some processors (the dark ends of their bar),
  and I can't explain them.

Two results have no bar and stay inside the wide band: the branching poll, and C1 code (within 3.2% of the unpatched
JDK). Downcalls, JNI or FFM, run the same code with the mode on and off.

Under "Real" are the changes I can account for:

- **`compareAcrossLoadMaskedStore`** uses a comparison as a store's mask across raw reads. On the Xeon 6973P-C (+12%)
  this is the cost of the rule for checks: the vector the loop compares against can't stay in a zmm register across
  the raw reads, so each iteration loads it from memory again. On the EPYC 9V74 (+9%) the loop does no extra work: with the mode on it is two instructions shorter and still slower. As a standalone program outside the JVM, the same loop got fast again with one added no-op.
- **`tailMaskedCopy`**, a segment copy whose last iteration is masked, got 4% to 15% faster because of an allocator change that came with the rule for checks: a value that is
  live around a loop but not used in it is no longer stored and reloaded on every iteration.

## What it assumes, and what it doesn't cover

It assumes that:

- no losable state is live across a Java call on Windows. That holds today because C2 treats every call as overwriting all vector and opmask registers;
- after a faulting null check, the thread continues at the null path, never at the access;
- HotSpot's own C++ code stays compiled without AVX;
- the Vector API tests a mask before using it for any access that might not fit in bounds with every lane on.

It doesn't cover:

- native code that the JVM resumes. The JVM can't change it;
- native code that returns from a downcall with a floating point exception switched on, which the calling
  convention forbids;
- a bounds check that a program builds itself from a *reduction* (an operation that folds all lanes into one value,
  such as a maximum) and relies on across a raw access. Nothing in Java itself or in the Vector API builds its checks
  that way.

It also leaves the window open. The clean solution would be to throw at the faulting access ("synchronously"), which
HotSpot's own comment on the routine that handles these faults asks for:

> The faulting unsafe accesses should be changed to throw the error synchronously instead.

That's a much larger C2 change, so I left it out.

---

## If you're affected today

### Find your kernel version

- Exact: run `python .github/scripts/kernel_ids.py` from this repository and read the `ntoskrnl.exe file version` line.
- Quick: run `winver`. It shows the OS build, such as 26200.7171. Before the dot, 26100 and 26200 both mean the
  26100 kernel (Windows 11 25H2 says 26200). The number after the dot is the kernel's revision, or a few steps above
  it.

### Find your row

| Windows | Kernel revision | Status | What to do |
|---|---|---|---|
| released Windows before build 26100 (Windows 10, 11 up to 23H2, Server 2016 to 2022) | any | not affected | nothing |
| Windows 11 24H2, 25H2 | 26100.1 to .6584 | affected | update Windows |
| Windows 11 24H2, 25H2 | 26100.6725 to .7824 | gated; 26100.7171, the one I installed, keeps state as shipped | update Windows to be sure |
| Windows 11 24H2, 25H2 | 26100.7920 and later (examined up to .9974) | fixed | nothing |
| Windows 11 26H1 | build 28000 | fixed | nothing |
| Server 2025 | 26100.1742 to .7462 (updates up to December 2025) | affected or gated | update to a 26100.32230 or later kernel, then the override or the JVM options |
| Server 2025 | 26100.32230 to .33828 (updates since January 2026) | gated, shipped switched off: loses state | the override or the JVM options |
| Insider previews (Microsoft's public test builds) of this generation | builds 26074 to 26376 | affected | the JVM options |

Native Arm64 programs follow the same revisions; what is lost there is the SVE state, and the JVM options are for
x64.

### What to do

**Update Windows:** install a cumulative update with kernel 26100.7920 or later (OS build 26100.7922, Microsoft's
update KB5077241).

**The registry override** (Server 2025, kernel 26100.32230 or later). It's an unsupported internal setting; I tested
it on 26100.32230. Set `EnabledState` to 2, which enables the fix, or delete the entry:

```text
HKLM\SYSTEM\CurrentControlSet\Control\FeatureManagement\Overrides\3\1150694031
    EnabledState = 2, then reboot
```

**The JVM options** (you need both):

```bat
java -XX:UseAVX=2 -XX:MaxVectorSize=16 ...
```

`-XX:UseAVX=2` takes away registers 16 to 31 and the opmasks; `-XX:MaxVectorSize=16` limits
vectors to 16 bytes (128 bits), so nothing lives above the low 128 bits of xmm0-15, the part every copy carries. A
seed of the reproducer that crashes three of my four Server 2025 VMs ran clean on all four with both.
`-XX:-UseFPUForSpilling` isn't a workaround: it only turns crashes into wrong results.

## Reproducing it

### Without a JVM

`native/xstate_stale_header.c` needs clang:

```bat
clang -O2 -mxsave -o xstate_stale_header.exe native/xstate_stale_header.c -ladvapi32 -lversion
xstate_stale_header.exe
```

It exits with 0 when nothing was lost, 1 when the bug reproduced, 2 when the CPU has no AVX.

### With a JVM

A `StressSeed` selects one compiled form of the loop per JDK build, so each build has its own seeds. With Temurin
27.0.1.0.2+1 on an AVX-512 machine, in `cmd.exe`:

```bat
javac --add-modules jdk.incubator.vector -d classes Repro.java
java -XX:+UnlockDiagnosticVMOptions -XX:+SafepointALot -XX:GuaranteedSafepointInterval=1 ^
     -XX:+StressGCM -XX:+StressLCM -XX:StressSeed=13 ^
     --add-modules jdk.incubator.vector -cp classes Repro 10 4
```

The arguments are seconds to run and threads. It prints `calls N, wrong results M`, and exits with 3 when
some were wrong. With this build, seeds 13, 18 and 25 crash within ten seconds on Server 2025 with AVX-512.

### The files CI used

Branch [`ci-jdk-notrap`](https://github.com/Auties00/jdk-c2-avx512-windows-repro/tree/ci-jdk-notrap) of this
repository holds what CI used and `main` lacks: the Arm64 counterpart of the C program, the loops of
`TestExceptionXStateLoss` as a standalone program, and the command lines.
