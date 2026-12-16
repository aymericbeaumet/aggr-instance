---
title: L4 In Small Pieces
link: https://tk.inc/blog/l4-in-small-pieces/
source: lobste-rs
published: 2026-12-12T02:02:12Z
updated: 2026-12-12T02:02:12Z
first_seen: 2026-12-16T07:58:22.506259265Z
authors:
- tk.inc via GrayGnome
labels:
- osdev
summary: Comments
content: extracted
html: 2026-12-12-l4-in-small-pieces.html
remote_preview:
  url: https://tk.inc/og/l4-in-small-pieces.png
  alt: L4 In Small Pieces, on the Tonic display
---

**We’re building a Phone. Phones need operating systems. And so this is a post about L4, my favorite operating system. In an era of liquid software, L4 is newly relevant. But it’s also a great bit of computer science to know.**

What if we could all agree on a tiny, irreducible core of what it means to be an operating system kernel? That core would have a simple, orthogonal, consistent API and fast, well-tested implementations. And those implementations would generally clock in at under 20,000 lines of code, small enough to understand, even fit into your head.

Because it’s so small, a micro-kernel like this would impose very few design decisions. It could be the core of an operating system like Linux, or the backend for a unikernel, or something like an RTOS, or some weird in-between thing. It consists only of the non-negotiable features that any operating system would need, and nothing else.

It exists. It’s Jochen Liedtke’s L4. Practically any wacky new operating system you come up with, you could start from L4, and L4 wouldn’t get in the way. You can confidently write “kernel code” for an L4-based OS without worrying about interrupt levels, RCUs, object lifecycles, and reference counts — all the things that will sneak up and panic your system a week after you roll it out.

In a world where building entirely new operating systems is plausible (maybe even reasonable), L4 is a handy tool to have in your kit. Let’s get into it.

* * *

Content warning: this article is going to expose you to some C code. I have three reassurances to offer:

1. You don’t really need to follow the C code line-by-line. You can let it wash over you like an R.E.M. lyric (reminder: I’m old) and trust that you’re getting the gist.
2. I’ve done a lot of weird presentational things to condense the code and comment it out and where I’ve hidden code behind a pop-out, I promise you don’t need to read it.
3. Stop being afraid of C code! It’s 2026, you can paste any of this into Claude and it’ll explain it to you. It’s an operating system post, come on!

I think the best way to understand L4 is to build a toy L4. So let’s you and I build an operating system together. That sounds ambitious, but part of my point is that it’s really not. We’re going to start real dumb, and end up somewhere close to L4.

I want us to begin somewhere basic: running a bare-metal “hello world”.

Weirdly, a majority of practicing software developers have never done this. Now’s your chance! Teenagers used to do this for fun after school in the 1990’s; it’s never been all that hard. But now it’s trivial, because the models have read all the data sheets for you already.

Here’s a hello-world on a hypothetical RISCV:

```c
kfunc__attribute__((noreturn, section(".text.bringup"))) void kmain(void)
{
    // you are not yet expected to understand this line:
    unsigned satp = 0x80000000u | ((unsigned)boot_root >> 12);

    <A blob of assembly you don't have to read ->

    console_byte('O');
    console_byte('K');
    console_byte('\n');
}
```

I’m pretending we have a memory-mapped console device, so we can see our program actually do something, without me writing 1000 words about debuggers. So on this particular RISCV, we can print a character like so:

Gah! C code!

Take the number `0x10000000u` and assume it’s an address in memory, of type “byte”. That’s what `(byte*)` means: “treat this value as an address”. `*(byte*)` (note the outer `*`) means “the value at this address”. “Volatile” is a hint to the compiler that this particular address has hardware sensitivity.

In other words: “write `outchr` to the memory address 0x10000000u”.

```c
    *(volatile byte *)0x10000000u = outchr;
```

And then, the page tables, mapping first the hypothetical console device and then 4MB of memory. In our bare-metal program, virtual and physical addresses are equivalent, so this is easy.

Don’t make me read C code.

These are preprocessor macros sugaring a 2-entry table. (V)alid, (r)ead, (w)rite, e(x)ecutable, (a)ccessed, and (d)irty. You’re not missing any logic here.

```c
unsigned boot_root[1024] aligned__attribute__((aligned(4096), section(".page_table"))) = {
    [0x10000000u >> 22] = PTE(0x10000000u, V | R | W | A | D),
    [0x80000000u >> 22] = PTE(0x80000000u, V | R | W | X | A | D),
};
```

Run it, if you like:

This kind of code was a lot more annoying to write a couple years ago. You’d likely spend about twice as much time poring over data sheets as writing it, and three times as much debugging it. The dopamine hit for getting this kind of stuff working was one of the sweeter rewards in all of programming, and the models have stolen that from you. But on the flip side, you can bang this out for 10 different architectures in a half hour or so.

At any rate, we now have a RISCV booting into `OK\n` on a console. Take a second to think about this: it’s just C code — it could easily be Rust — and you can write more C code to make it do more than print.

* * *

Now, even for the sake of argument, I wouldn’t call `OK\n` an operating system. But we can get very close to one with one more conceptual jump: context switches.

Let’s make this thing run multiple tasks.

First we need to precisely define what “context” means. All we need is a C structure that holds metadata about a task. The metadata is simply the register values.

With `struct Context` in place, we can define and initialize a “task”:

```c
typedef alignedstruct __attribute__((aligned(PAGE))) {
    u32 root[1024], leaves[1024], data[1024];
    u8 stack[PAGE];
    Context context;
} Task;

void prepare_task(Task *task, u32 code) {
    <Set up per-task memory maps ->

    // data starts at 2000h

    task->context.pc = 0x1000;
    task->context.regs[2] = 0x7000 + PAGE;

    task->context.status = 0;
}
```

code starts at 1000h

stack page starts at 7000h; stack pointer starts at 8000h

Notice that we’re building page tables here; in other words, each “task” runs in its own address space. They all share a “kernel” mapping. But a variable at, say, 2004h in task “a” doesn’t map to the same physical memory as 2004h in task “b”.

This is kind of a big deal, right? Of course, it’s how basically every OS kernel works. But it’s useful to see how little setup is involved in getting that to happen.

We still need task scheduling. For now, let’s cheat. We’ll schedule cooperatively. To do that, we’ll introduce “system calls”. On this RISCV, a syscall is the `ecall` instruction with the operation in the `a7` register and the argument in the `a0` register.

RISCV `ecall` generates a trap, which we need to handle. Handling a trap means transparently jumping into a trap handler and then back to the original code; it’s like a special-purpose context switch. But that’s not hard; all you do is copy our current registers into memory and jump.

All the action in this design is in the trap handler itself.

C code

Just click the highlighted lines. It’s annotated generously.

```c
void handle_trap(Context *frame)
{
    frame->pc += 4;

    u32 op  = frame->regs[17];
    u32 arg = frame->regs[10];
    frame->regs[10 /*a0*/] = 0;

    if(op == 1 /* putc syscall */) {
        putc(arg);
        return;
    }

    /* context switch yield syscall: */
    tasks[current]->context = *frame;
    current ^= 1;
    *frame = tasks[current]->context;

    set_address_space(tasks[current]);
}
```

advance the program past the ecall insn

op = a7

arg = a0

a0 = 0 (retval)

save the current context

switch to the "other" task

load its context

And `set_address_space`?

wtf?

Okay, fair enough this time.

A “CSR” (“control/status register”) is a knob the hardware exposes. There’s lots of them and they all do different things. Here we’re writing the `satp` CSR.

`CSR_WRITE` is a macro that wraps the `csrw` (“write CSR”) RISCV instruction.

`SV32` puts us (or keeps us) in 32 bit address translation mode. The `satp` CSR holds that `SV32` setting, plus the page offset (hence the shift) of the current task.

We `sfence` after changing contexts to flush cached address translations.

```c
static void set_address_space(Task *task)
{
    CSR_WRITE(satp, SV32 | ((u32)task->root >> PAGE_SHIFT));
    __asm__ volatile("sfence.vma zero, zero" : : : "memory");
}
```

Freeze frame on the `satp` register for a moment. It’s a pattern that recurs across every popular architecture, and if you’ve never written a kernel-level context switch it’s a pretty neat detail to know about.

`satp` holds a pointer to the root of the page table. More precisely, it holds the physical page number of the root of the page table. On x64, `satp` would be called `cr3`. On ARM, it’s `TTBR0_EL1`.

Same principle in each architecture: to switch between processes (or tasks, or whatever you call them), you switch address spaces. And to do that, all you do is write the root of the new page table to some register.

I don’t know. When I learned this, back in the long-long-ago (but still later in my career than [Colin Percival would approve of](https://www.daemonology.net/blog/2012-10-09-software-development-final-exam-part-2.html)), I remember thinking “That’s it? That’s so much simpler than I thought it would be.” That simplicity is going to be important for understanding L4.

At this point, we’ve got the bits in place, so we can write code like this:

```c
inlinestatic inline __attribute__((always_inline)) void count(char id) {
    /* just count to 10, yielding control each step */
    int counter = 0;
    while(counter < 10) {
        syscall(WRITE_CHAR, id);
        syscall(WRITE_CHAR, '0' + counter++);
        syscall(WRITE_CHAR, ' ');
        syscall(YIELD, 0);
    }
}

USER_CODE("a") void program_a(void) {
    count('a');
}

USER_CODE("b") void program_b(void) {
    count('b');
}

void kernel_main(void) {
    prepare_task(tasks[0], (u32)program_a);
    prepare_task(tasks[1], (u32)program_b);
    set_address_space(tasks[0]);
    <enter_first(&tasks[0]->context); ->
}
```

And this will sort of work!

* * *

At this point, we really do have a sort of OS!

We’re missing preemptive scheduling. Feels important! But preemptive scheduling is just the cooperative scheduling we were doing, hooked up to a timer. See?

If we stopped there, we’d have something like a unikernel — most unikernels don’t even have address space switching. A unikernel is this thing we built, plus a libc. People use unikernels to ship real things, like Node.js apps.

In our trap handler, we had code that looked like this:

```c
    if(op == 1 /* putc syscall */) {
        putc(arg);
        return;
    }
```

And obviously, you could turn that `if` into a `switch`, and start adding more system calls.

Since we support multiple tasks, a handy thing to add would be some minimalist notion of IPC. We could, for instance, allow tasks on this system to exchange a register-length message.

Now we can write code that looks like this:

```c
<u32 ipc(u32 word); ->

USER_CODE("a") void program_a(void)
{
    for (;;) {
        u32 received = ipc('A');
        syscall(WRITE_CHAR, received);
    }
}

USER_CODE("b") void program_b(void)
{
    for (;;) {
        u32 received = ipc('B');
        syscall(WRITE_CHAR, received);
    }
}
```

If you want to see it run:

This is single-word IPC, which seems somewhat limiting. But you could get reasonably far with it: have messages be page-aligned, allowing that message word to carry a pointer while leaving a bunch of signaling bits. Then have the IPC system call check those signaling bits and use them to copy memory from one task to another. If you built a real system like this, you’d pay close attention to this particular bit of code, and make it as fast and clean as possible.

Remember what I said earlier: this is all just C code we’ve booted our hardware into. We can make it do more stuff by writing more C code. And now we’ve built ourselves a small library of abstractions: task switching, address spaces, system calls (and a nominal “kernel” space to run them in).

Now that you see how straightforward this all is, your immediate instinct might be to go wire up a bunch more system calls. That’s what I’d want to do. Resist that urge! You’ll end up implementing Unix. We’re not trying to build a crappy Unix; we’re trying to build a crappy L4.

* * *

There’s only one more piece to this puzzle: memory mapping. Our toy kernel has fixed (and small) address maps for tasks. That won’t do; real programs allocate memory dynamically.

What most OS designers do here is straightforward: [write a memory allocator](https://www.cs.jhu.edu/~huang/cs318/fall21/readings/wilson.pdf) (hooked up to code that manages page tables), stick that in the kernel, and give it a system call interface, like `map` and `unmap`. You’d call this a “virtual memory system”. Your virtual memory system would also handle “paging in” memory from swap.

Let’s consider an alternative.

Instead of hosting a memory allocator in the kernel, start the system up with a root task that has all available memory mapped into it.

Then, arrange for every other task to descend from the root.

When they need memory, don’t ask the kernel for it with a `map` system call. Instead, have them call upon their ancestor tasks for memory, using the `ipc` system call. The ancestor responds with a special message with a “mapping” field; it has a side-effect of mapping memory in the task that receives it.

We’ve crammed memory management into IPC, which seems like a cosmetic change. Kind of an ugly one, too.

But look what that buys us! We made address mapping recursive. Every “parent” task is a kind of “kernel” for its descendants. Your memory layout is whatever your parent task says it is.

And memory management stops being the “kernel’s” job. The virtual memory system is a userland concern. The kernel is (much) smaller, and now normal user programs can define their own virtual memory systems. The kernel does the bare minimum needed to make that userland code small and legible, hiding the PTEs and TLB flushes and such.

That leaves paging. In a real operating system, we assume not all the memory in a task is resident; it gets swapped in and out as the task runs. This is the other big job of a virtual memory system. It seems like a job for the kernel: what happens when a task tries to lay its hands on, say, 2088h, and the associated page at 2000h isn’t currently mapped?

But here it’s (mostly) not a job for the kernel. Here, when a task hits an unmapped 2088h address, a page fault occurs and hits our kernel trap handler. The trap handler simply hot-potatoes the fault into an IPC message. The IPC message is sent to the faulting task’s parent (or some other supervising task).

Userland tasks figure out how to handle paging from there. A normal virtual memory system would shuttle blocks between disk and RAM. But L4 means yours can page through a compressor, or to S3, or a neighboring device.

Keep in mind: device interfaces are mostly control registers mapped to ranges of memory (“MMIO”), which means tasks can selectively inherit device access. Wire interrupts to IPC. Device drivers now live in userland, too.

In this system, threads are addressable kernel objects. And you’d still probably have a system call that creates them. But address maps aren’t. “Tasks” or “processes” might not be, either. **Most things that are first-class kernel objects in normal operating systems get kicked out of the kernel in this operating system.**

We have arrived, somewhere in the vicinity of a crappy L4.

* * *

It’s 1995 and Jochen Liedtke has a bug up his ass. He’s a microkernel researcher, and a consensus is emerging that microkernels are a dead end, because they’re too slow. They have untenable context switching and IPC overhead.

But Liedtke has spent the last several years optimizing the living hell out of IPC. [His system, called L3](https://dl.acm.org/doi/epdf/10.1145/168619.168633), carefully engineers a fast path for IPC calls:

- A tight system call API with a fused “reply-and-wait-for-next message” call
- Direct IPC message copies between address spaces
- Short IPC messages in registers
- Everything laid out to fit cache lines and the TLB.

He’s won a 20x performance improvement over Mach, shipped it to a bunch of customers around Germany, and wonders why that hasn’t settled the debate over microkernels.

Liedtke has a thesis: the problem with microkernels is that almost everybody sucks at writing them. Researchers publish papers full of measurements that argue for monolithic kernels. But they’re not studying microkernels; they’re discovering how bad Mach is.

To prove the point, he builds a successor to L3. Unlike L3, the new OS has a unifying design rule: *A concept is tolerated inside the µ-kernel only if moving it outside the kernel, i.e. permitting competing implementations, would prevent the implementation of the system’s required functionality.* Today, this is called “Liedtke’s principle of minimality”, and the operating system is called L4.

[The original L4 paper](https://dl.acm.org/doi/pdf/10.1145/224057.224075) is fun and easy to read (Liedtke’s work has a lot of personality). It’s mostly not about what we’ve been talking about here. A lot of it is Liedtke looking at some measurement somebody (often John Ousterhout) took of a Unix system, and then coming up with an alternative design where, for instance, x86 segment registers are used to fake address space IDs in the untagged Pentium TLB so that you can context switch without even touching cr3, so checkmate, atheists.

What endures in the paper is the aforementioned minimality principle and a high-level design, the one we walked through in this post:

- Threads are one of the only addressable kernel objects.
- IPC is the most important system call.
- Virtual memory is managed in userland using IPC, with a tree of threads starting at some root that gets all of memory (“sigma0”).
- So is almost everything else, from filesystems to device drivers.

Like “Unix” with operating systems and “Lisp” with languages, L4 is not so much a single operating system as it is a family of them. You’ve probably never knowingly used an L4, but they run in billions of consumer devices. For instance, they form the basis of Secure Enclave Processor Operating System in every iPhone.

[There’s a good paper by Kevin Elphinstone and Gernot Heiser](https://dl.acm.org/doi/epdf/10.1145/2517349.2522720) (two of the seL4 people) that lays out the family tree of L4s and a history of what opinionated Liedtke designs survived and which, like “clans and chiefs” task hierarchies and synchronous messaging, have fallen by the wayside.

Tragically, Jochen Liedtke died on the way back from the 2001 SOSP conference. You get the feeling it would have been fun to read his 2026 survey of where all this OS design stuff landed.

* * *

Today, when people talk about L4, it’s almost always [about seL4](https://github.com/SEL4/sel4), a minimalist L4 that’s “proven secure”. Formal verification is always a good thing, but that proof means a lot less in real-world systems than you’d expect, and security is not the most interesting attribute of L4.

What’s important about L4 is bigger than security. It’s the idea of an irreducible core kernel that can run Linux, or Android, or a dozen other operating systems. It’s a fixed star in a constellation of shifting system designs. Things are changing so fast, it’s reassuring to have some basic, solid foundations to rely on. Liedtke’s minimality offers that, and the ability to think about even vibe-coded monstrosities modularly (so long as you start from L4).

One of my weirdest core beliefs is that you can do a lot of really strong modern systems design by crate-digging through CS papers from the 1990s. Like today, the ‘90s were a time of really intense change. The decade started with a lot of open systems research questions and basically converged on TCP/IP, HTTP, and Linux. A lot of good ideas got left by the wayside. For a long time, it’s been too expensive and awkward to rehabilitate them. But not anymore. This is a fun time to be a computer-science-enjoyer.
