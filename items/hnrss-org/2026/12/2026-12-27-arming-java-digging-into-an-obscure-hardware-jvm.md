---
title: 'ARMing Java: digging into an obscure hardware JVM'
link: https://fractalfir.github.io/generated_html/jazelle.html
source: hnrss-org
published: 2026-12-27T17:39:29Z
updated: 2026-12-27T17:39:29Z
first_seen: 2026-12-30T21:14:23.952310925Z
authors:
- mands
content: extracted
html: 2026-12-27-arming-java-digging-into-an-obscure-hardware-jvm.html
remote_preview:
  url: https://fractalfir.github.io/images/Reddit_Mark_OnWhite.svg
  alt: Link to my reddit account.
---

The turn of the millennium was a weird time. People were worried about two 9s switching to 0s, breaking the entire internet. Some felt like history had ended, and we would live in an eternal age of peace and enlightenment. And some people thought it would be wise to run Java in hardware.

Let's party like it's 1999, and run some Java in hardware.

## Why?

![Math Deer, talking on a brick phone](https://fractalfir.github.io/images/math_deer/math_deer_phone.png) Your first thought about running Java in hardware may be: why?

From the perspective of a modern man, there seems to be no reason to create a processor with any dedicated support for running Java bytecode directly.

However, you have to take into account that back then, things were not so simple.

## RAMpocalypse

Nowadays, we are used to machines with gigabytes of RAM, and processors capable of executing billions of instructions per second.

```js
// 546 kilobytes of JS
const _ = require("lodash");
console.log(_.add(2, 2)); // 4
```

Back then, your mobile phone would likely be running with as little as 200 kilobytes of memory, and a processor which could barely keep up with even the simplest of tasks.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)The [Java ME specification](https://jcp.org/en/jsr/detail?id=30) targets devices with between 160 and 512 kilobytes of total memory - RAM and ROM combined.

```rust
// 256 x 256 pixels, 3 bytes each: 192 KB.
let cool_cat_picture = RgbImage::new(256, 256);
// 8 kilobytes of RAM left (╥_╥)
```

In order to get anything there running at all, you had to be creative and conservative with your resources.

![Math Deer, confused, squashing a phone with a giant coffee mug](https://fractalfir.github.io/images/math_deer/math_deer_coffee_squash_r.png) That led to a few trade-offs. How the hell do you get Java running there?

## 2000% more Java per your Java

You could try just-in-time compilation, but that requires you to compile the code on device. And can you imagine compiling code on a machine that weak in any reasonable time frame?

```rust
// SLOWWWWWWW
let native_code = compiler.compile(java_code);
// Native instructions go brrr
native_code.run();
```

You could try interpreting it, but remember, this is the 2000s. The interpreters are slow. Painfully slow.

```rust
while let Some(instruction) = instruction_stream.next() {
    // SLOW: runtime match over the opcode
    match instruction {
        /* ... */
        IADD => stack.push(stack.pop() + stack.pop()),
    }
}
```

Somebody had a bright idea.

![Math Deer, cramming a Java box into an ARM-shaped hole](https://fractalfir.github.io/images/math_deer/math_deer_java_hole.png) The only reason we need a compiler or an interpreter at all is that the instructions we want to run are not the instructions the hardware can run.

*What if it could?*

Then we would have no need for an interpreter or a just-in-time compiler. We would be able to start executing code instantaneously, and have no overhead of compilation.

That was the idea behind a few projects, such as Sun's [picoJava](https://en.wikipedia.org/wiki/PicoJava) and ARM's Jazelle.

## Jazelle

The way Jazelle worked, from the perspective of a programmer, was deceptively simple. You had one instruction, branch to Jazelle (`BXJ`), and by running it, you could jump to Java bytecode just like you would jump to an ARM instruction.

```armasm
    mov  r0, #1
    mcr  p14, 7, r0, c2, c0, 0  @ c2 bit 0: enable Jazelle
    ldr  r5, =handlers          @ array of software fallbacks
    ldr  r6, =java_stack        @ Java stack pointer
    ldr  r7, =locals            @ Java local variables
    ldr  lr, =bytecode          @ pointer to the Java bytecode we will run
    ldr  r12, =jazelle_disabled @ the CPU will jump here if it can't enter Jazelle
    bxj  r12                    @ and we are in Java land!
```

The way it worked in hardware was that there was a thin layer right before the decoder, which would change Java instructions into a sequence of ARM instructions that the processor could execute.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)I cannot verify that this is how Jazelle works, since I did not delid the CPU and look at it under a microscope. But I feel like trusting ARM here - their marketing is fine. This way, at the cost of adding very little hardware, your ARM CPU was able to execute Java at a decent speed.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)I have compared Jazelle against OpenJDK 17, a very modern Java virtual machine. Its just-in-time compiler, after giving it some time to warm up, was 2.1 times faster than Jazelle, while its interpreter was 8.5 times slower. Granted, this was a simple loop which ran in Jazelle only, and didn't need the software fallbacks, so it shows Jazelle at its strongest. Still, you can get about half the speed of a modern JIT without any just-in-time compilation. Imagine how this comparison would look back in the 2000s.

But you may already have some questions. Some Java instructions, such as `invokespecial`, perform complex operations, and executing them efficiently in hardware seems almost infeasible. And you would be right to suspect there is something afoot here.

What Jazelle did was execute most Java instructions in hardware, and fall back to software when it encountered an instruction it could not run.

```armasm
handlers:
    @ ...
    .word handle_new            @ 0xbb: new
    @ ...

handle_new:
    @ Allocation is a complex process which couldn't be
    @ implemented in hardware, so we will call into the
    @ JVM's allocator.
    bl   jvm_new_object
```

The way this worked was that you had to fill in a table with a software fallback routine for every Java opcode. If the hardware you had did not support that instruction, it would jump to your fallback implementation. If it did support your instruction, your handler would simply never be used.

![A flowchart of Jazelle execution. Jazelle takes the next bytecode and checks if the CPU can execute it. If yes, it](https://fractalfir.github.io/images/jazelle/bytecode_flow.png)

This would allow ARM to add or remove support for instructions a per-model basis, without needing to change the actual Java virtual machines that would run that processor. In a way, the Java execution in hardware was a transparent accelerator.

## Endangered Jazelle

![Math Deer, meeting a real gazelle by a tree](https://fractalfir.github.io/images/math_deer/math_deer_gazelle_r.png) All of this sounds cool and all, but you may wonder: why the hell have I never heard of Jazelle?

The answer is that even though it is of my favorite old pieces of hardware, it never really found its place.

Turns out that the problems at the turn of the millennium were quite often just the problems at the turn of the millennium. RAM got cheaper and more plentiful, processors got more powerful, and more people started to use ahead-of-time compilation for Java.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)Android, of the biggest mobile users of Java, never actually used a JVM which could be accelerated by Jazelle. From the very start, Android used something called [Dalvik](https://source.android.com/docs/core/runtime), its own optimized virtual machine with its own bytecode. Dalvik was register-based, meaning its bytecode was totally incompatible with Jazelle. Later, Android switched to ahead-of-time compilation with ART, meaning Jazelle never could have accelerated Android. I believe the success of Android was of the final nails in Jazelle's coffin.

It is surprisingly difficult to find any device which was known to use Jazelle nowadays. In my research, I mostly encountered odd phones or headsets sold only in Japan, or other such obscurities. Finding actual Jazelle-using devices turned out to be a pickle.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)There seem to be quite a few more chips that had Jazelle, but almost none of them used it, which made them useless for my reverse engineering. I wanted to make sure the CPU I bought supports Jazelle fully. Some later Jazelle CPUs contain what is called a trivial implementation, which makes every attempt to enter Jazelle fail. I really did not want a bum CPU like that.

However, I did manage to snag one surprising device with Jazelle support, that being the Raspberry Pi 1 Model B+.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)The Pi's CPU is the [ARM1176JZF-S](https://developer.arm.com/documentation/ddi0301/latest/). The J there stands for Jazelle, meaning this chip supports our little silly extension.

![My Raspberry Pi 1 Model B+, sitting in a nest of cables. All of the experiments in this article ran on it.](https://fractalfir.github.io/images/jazelle/raspberry_pi_1b_plus.webp)

And even though Jazelle may seem irrelevant now, I still feel it is interesting enough to try to dissect what is going on behind the scenes.

## The inner workings of Jazelle

There has been some prior art looking into Jazelle. You can find [this Hackspire article](https://hackspire.org/index.php/Jazelle), which describes 4 of its configuration registers and the way the handlers work.

I will try explaining the inner workings of Jazelle step by step, and then go over the c4 register, and 9 hardware-accelerated operations whose behavior nobody documented.

## A tiny JVM

You may first think: okay, how do I create a minimal Java virtual machine, which is capable of accelerating code with Jazelle?

This is what we will now do - create a tiny virtual machine capable of running Java bytecode, in Rust. For now, it will be limited to simple bytecode, such as `iadd`.

Poking at raw registers in assembly is fun and all, but we can try to create a nice wrapper around what we know.

First and foremost, we can create a simple JVM struct. This is where we will hold all of our handlers, and this is also where we will hold the way we access the Jazelle configuration registers.

```rust
/// A tiny, Jazelle-accelerated JVM.
struct Jvm {
    /// Handlers for every Java opcode and error.
    handlers: Box<HandlerTable>,
    /// The JVM stack.
    stack: Box<JavaStack>,
    /// The local variables for our function.
    locals: Box<[u32; 64]>,
    /// Constants the bytecode can refer to. Needed later.
    constant_pool: Box<[u32; 256]>,
}
impl Jvm {
    /// Sets the c2 config register.
    fn set_c2(&self, value: u32) {
        unsafe { core::arch::asm!("mcr p14, 7, {v}, c2, c0, 0", v = in(reg) value) };
    }
}
```

First, the handlers. As I said, we have a handler for each Java opcode, but that is not the whole set of handlers. We will also have a few for when things go wrong.

We allocate a buffer for all of our handlers. We will store the addresses of our handlers in it, but for now, it will be filled with zeros.

```rust
/// 256 opcodes, plus exception/error handlers.
const HANDLER_COUNT: usize = 262;
/// The hardware requires the table to be aligned to 1024 bytes
/// (it uses the lower bits of the pointer to store some metadata).
/// Each entry holds the address of a handler for a given error/missing bytecode.
#[repr(C, align(1024))]
struct HandlerTable([usize; HANDLER_COUNT]);

// No handlers yet - zeros as placeholders.
let handlers = Box::new(HandlerTable([0; HANDLER_COUNT]));
```

If you are familiar with Java bytecode, you may also know it is a stack-based virtual machine, meaning all of the opcodes operate on a stack. There are no registers - opcodes just pop values from the stack, and push values to the stack.

Let's allocate a sufficiently aligned stack.

```rust
/// The Java stack consists of 32-bit words.
#[repr(C, align(4))]
struct JavaStack([u32; 1024]);

let stack = Box::new(JavaStack([0; 1024]));
```

As you know, functions tend to have local variables.

Local variables need space, so let's allocate a small buffer for them.

```rust
let locals = Box::new([0u32; 64]);
```

All we need is our bytecode. In this case, we want to execute a single Java `iadd` instruction. Not that impressive for a hardware accelerator, but we've got to start somewhere.

```rust
let bytecode = [
    ICONST_2, // push 2
    ICONST_2, // push 2
    IADD,     // add the 2 numbers on the stack
    IRETURN,  // return the result
];
```

![A diagram of stack transitions between Java bytecode instructions. ICONST_2 pushes a 32-bit value of 2. The second ICONST_2 pushes another value of 2. IADD pops both values and adds them together, resulting in a value of 4. Then IRETURN pops that value and returns it.](https://fractalfir.github.io/images/jazelle/stack_2_plus_2.png)

## Entering Jazelle

Now that we have all of our things within our JVM wrapper set up, we can start executing code.

Sadly, we will have to write a tiny bit of assembly here, mainly because the Jazelle instructions are obscure, and they do not have wrappers in Rust's intrinsics.

![A diagram showing what Jazelle keeps in each register. r5 holds the handler table, r6 the Java stack, r7 the local variables, r8 the constant pool, and lr points to the bytecode.](https://fractalfir.github.io/images/jazelle/registers.png)

We will represent our Java virtual machine's state with one struct.

```rust
/// The values needed by Jazelle.
#[repr(C)]
struct EntryState {
    handlers: *const HandlerTable, // r5
    stack: *mut u32,               // r6
    locals: *mut u32,              // r7
    constant_pool: *const u32,     // r8, unused for now
    bytecode: *const u8,           // lr
}
```

This tiny thunk copies data from our JVM struct into the registers Jazelle expects.

On exit, Jazelle will jump to our exit label, and read back what Jazelle has modified - our stack pointer.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)I have mentioned trivial implementations of Jazelle. How did they work? Well, if Jazelle is unavailable or disabled, `BXJ` just acts like a normal branch to the same address. So effectively, `BXJ` is a branch and a check for Jazelle, meaning we can have a fallback path, and fall back to a normal interpreter.

```rust
#[unsafe(naked)]
unsafe extern "C" fn enter_jazelle(state: *const EntryState) -> *mut u32 {
    core::arch::naked_asm!(
        "push {{r4-r11, lr}}",
        "ldr r5, [r0, #0]",  // array of software fallbacks
        "ldr r6, [r0, #4]",  // Java stack pointer
        "ldr r7, [r0, #8]",  // Java local variables
        "ldr lr, [r0, #16]", // pointer to the Java bytecode we will run
        "adr r9, 1f",        // return address for exit_jazelle
        "adr r12, 1f",       // the CPU will jump here if it can't enter Jazelle
        "bxj r12",           // and we are in Java land!
        "1:",
        "pop {{r4-r11, pc}}",
    )
}

/// Jazelle jumps here on `ireturn`. Save the Java stack pointer,
/// and return to `enter_jazelle`.
#[unsafe(naked)]
unsafe extern "C" fn exit_jazelle() {
    core::arch::naked_asm!("mov r0, r6", "bx r9")
}
```

Let's implement `Jvm::new`, and set our JVM struct up.

```rust
impl Jvm {
    fn new() -> Self {
        Self {
            handlers: Box::new(HandlerTable([0; HANDLER_COUNT])),
            stack: Box::new(JavaStack([0; 1024])),
            locals: Box::new([0; 64]),
            constant_pool: Box::new([0; 256]),
        }
    }
}
```

And finally, a nice wrapper allowing us to run arbitrary Java bytecode.

```rust
impl Jvm {
    /// Runs the bytecode, and returns the top of the Java stack.
    fn run(&mut self, bytecode: &[u8]) -> u32 {
        // We always need a handler for `ireturn`, in order to be able to get back to Rust.
        self.handlers.0[IRETURN as usize] = exit_jazelle as usize;
        self.set_c2(1); // turn Jazelle on
        // Java instructions are fetched the same way as any other ARM instruction would be.
        // It must be in executable memory.
        let code = copy_to_executable_memory(bytecode);
        let state = EntryState {
            handlers: &*self.handlers,
            stack: self.stack.0.as_mut_ptr(),
            locals: self.locals.as_mut_ptr(),
            constant_pool: self.constant_pool.as_ptr(),
            bytecode: code.as_ptr(),
        };
        let stack_pointer = unsafe { enter_jazelle(&state) };
        unsafe { *stack_pointer.sub(1) }
    }
}
```

I have purposely skipped the things that we do not need quite yet, like the constant pool, or other such thingamabobs, because this is the minimal state needed to get our JVM running.

Let's start running code.

```rust
let mut jvm = Jvm::new();
assert_eq!(jvm.run(&bytecode), 2 + 2);
```

And it runs! 2 + 2 indeed equals 4.

## Handlers

Cool. But what happens if we try to run an instruction that is not supported by Jazelle?

```rust
jvm.run(&[ALOAD_0, INVOKEVIRTUAL, 0x00, 0x01]);
// Segmentation fault (core dumped)
```

Ouch, we got a segfault. Why?

We have not set up a handler. We just created an array filled with zeros.

How do we set up handlers for Jazelle? You may think it is as easy as creating a table of function pointers. Sadly, that is not the case. I lied a tiny bit.

You see, Jazelle does not *call* a handler, it simply *jumps* to it. The difference is crucial.

Functions tend to have ABIs, meaning they pass specific things in specific registers, and, for example, return via the branch to link register instruction. However, Jazelle wants you to return to the Jazelle state by running the branch to Jazelle instruction, and it passes its data in completely different places.

That's not going to work for us. Ideally, we would have something like this.

```rust
/// Registers saved by our trampoline.
#[repr(C)]
struct JazelleState {
    regs: [u32; 13], // r0-r12
    pc: u32,         // lr: the bytecode pointer
}

trait Handler {
    fn handle(state: &mut JazelleState);
}
```

A simple safe Rust trait, which we can implement and get handlers for arbitrary bytecodes.

Well, how could we wire this together with the problematic ABI?

Thankfully, in Rust, we have something called naked functions.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)Stable since [Rust 1.88](https://blog.rust-lang.org/2025/06/26/Rust-1.88.0/). They allow us to write a function that consists of nothing but raw assembly.

```rust
extern "C" fn call_handler<H: Handler>(state: &mut JazelleState) {
    H::handle(state)
}

#[unsafe(naked)]
unsafe extern "C" fn trampoline<H: Handler>() {
    core::arch::naked_asm!(
        "push {{r0-r12, lr}}", // save the Java registers...
        "mov r0, sp",          // ...and pass a pointer to them to Rust
        "mov r4, sp",          // (r4 survives the call, and gets restored by the pop)
        "bic sp, sp, #7",      // Rust expects an 8-byte aligned stack
        "bl {handler}",        // a perfectly normal call
        "mov sp, r4",
        "pop {{r0-r12, lr}}",  // load the (changed) state back
        "bxj r12",             // and jump right back into Java
        handler = sym call_handler::<H>,
    )
}
```

This is a generic naked function, which takes a `Handler` trait. This wrapper function will move the Jazelle data around to prepare for a normal function call, execute the function call, and upon returning from that Rust function, it will branch back to Jazelle state.

![A diagram of how a handler gets called. Jazelle jumps to our trampoline, which calls the Rust handler, and then jumps back into Jazelle with bxj.](https://fractalfir.github.io/images/jazelle/handler_flow.png)

This will allow us to write handlers much more easily.

```rust
impl JazelleState {
    fn pop(&mut self) -> u32 {
        self.regs[6] -= 4;
        unsafe { *(self.regs[6] as *const u32) }
    }
    fn push(&mut self, value: u32) {
        unsafe { *(self.regs[6] as *mut u32) = value };
        self.regs[6] += 4;
    }
}

struct FAdd;
impl Handler for FAdd {
    fn handle(state: &mut JazelleState) {
        let b = f32::from_bits(state.pop());
        let a = f32::from_bits(state.pop());
        state.push((a + b).to_bits());
        state.pc += 1; // advance the bytecode pointer to the next instruction
    }
}

impl Jvm {
    fn set_handler(&mut self, opcode: u8, handler: unsafe extern "C" fn()) {
        self.handlers.0[opcode as usize] = handler as usize;
    }
}
jvm.set_handler(FADD, trampoline::<FAdd>);
```

Voilà! We have just implemented a proper handler, and now we are capable of executing any Java code we would like.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)Well, yes, this is a "draw the rest of the owl" situation. Of course, in order to create a full JVM, you need a garbage collector, a class loader, etc., etc., etc. But all of that will be left as an exercise to the reader ;) All we need to do is set up a few more handlers.

## Arrays and c3

That was cool. You may start thinking about more complicated Java functions. For example, what happens when you try to load data from an array?

```rust
// Our array.
#[repr(C)]
struct JavaArray {
    length: u32,    // word 0 - length
    data: *mut i32, // word 1 - data pointer
}

let get_element = [
    ALOAD_0, // load local variable 0, the array
    ILOAD_1, // load local variable 1, the index
    IALOAD,  // index into the array
    IRETURN, // return the read value
];
```

This may seem like something that the hardware could do with ease. After all, reading from an array is only a bounds check,

```rust
let index = stack.pop();
let array = stack.pop() as *const JavaArray;
if index >= (*array).length {
    return out_of_bounds_trap();
}
```

a pointer increment,

```rust
let element = (*array).data.add(index as usize);
```

and a load.

```rust
stack.push(*element);
```

However, it is not so easy. Why? Jazelle was not designed to work with one specific Java virtual machine.

Jazelle needs to know where the bounds are. For example, if I have an array of 5 elements, how the hell can Jazelle tell that it is an array of 5 elements?

![A diagram of how our arrays and objects look in memory. An array has its length in word 0, and a pointer to its data in word 1. An object has 4 header words, followed by its fields.](https://fractalfir.github.io/images/jazelle/memory_layout.png)

Java objects also tend to have an object header, with some potential metadata, and that header can differ between Java virtual machines.

ARM did something clever here. By setting up the c3 register, we can tell Jazelle at what offset the length is, and at what offset the data is.

This way, different Java virtual machines running on Jazelle could set their own configuration. And since the operating system could mark the Jazelle configuration as invalid on a context switch (by clearing a bit in the JOSCR register), different Java virtual machines using Jazelle could even coexist. After a context switch, Jazelle would jump to a special handler, where each JVM would simply reprogram its own configuration values.

![A timeline with 3 lanes: Java Virtual Machine A, the OS, and Java Virtual Machine B. JVM A runs, then a context switch occurs, and the OS clears the valid bit. JVM B enters Jazelle with BXJ, hits the invalid config handler, reloads its own configuration registers, and runs.](https://fractalfir.github.io/images/jazelle/two_jvms.png)

```rust
impl Jvm {
    /// Sets the c3 config register.
    fn set_c3(&self, value: u32) {
        unsafe { core::arch::asm!("mcr p14, 7, {v}, c3, c0, 0", v = in(reg) value) };
    }
}

jvm.set_c3(
    1 << 8    // the data pointer is in word 1
    | 0 << 12, // the length is in word 0
);
```

![The bit layout of the c3 register, showing where the array length, the array data offset, the static field offset, the field offset and the shift sit. It is filled in with two example values: the power-on value 0x00340BA4 and 1 << 8.](https://fractalfir.github.io/images/jazelle/c3_layout.png)

All of this is already cool. Java instructions, array loads, executing in hardware.

## Poking at registers

![Math Deer, poking a chip with a stick](https://fractalfir.github.io/images/math_deer/math_deer_poke_regs_r.png) I have mentioned the Jazelle configuration registers before. You may wonder: what is in those registers? What do they do?

We have a few documented ones:

- **c0**, the Jazelle ID register. It simply tells you who has implemented this particular version of Jazelle.
- **c1** (JOSCR), a privileged register that only the OS can write to. By writing to it, the OS can clear the Jazelle configuration state on a context switch, which is useful for having multiple Java virtual machines running at the same time.
- **c2**, the main configuration register, which we can write to, to enable Jazelle.
- **c3**, the array/object layout register.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)Even though the ARM manual says that some of these registers are privileged-only, they seem not to be on this core.

That's cool and all, but I'm a bit of a silly critter, and I like to poke in places where I should not poke.

I know, for example, that writing to a register that is protected by the kernel faults. But what happens if we try to write to registers that do not exist?

In order to do this, we first need a bit of setup. The way I handled it in my research is I created a fork of the process, which would execute that instruction, and then tell the parent process if it has faulted or not. This way, I could run those tests in a standard Rust test function, without the fear of crashing my test harness.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)Forking was simply the easiest way of doing it. Now, you may argue I should have caught the SIGSEGV instead. I have considered that, but it would be kind of annoying. I would have to distinguish between invalid memory accesses and invalid instructions, and I would have to carefully write a piece of code that would check the reason why we faulted. It is far, far easier to just fork for a tiny bit of time, in a place where I know what the fault will be.

```rust
/// Runs `f` in a child process, and tells us if it crashed.
fn faults(f: impl FnOnce()) -> bool {
    match unsafe { libc::fork() } {
        0 => {
            f();
            unsafe { libc::_exit(0) }
        }
        child => {
            let mut status = 0;
            unsafe { libc::waitpid(child, &mut status, 0) };
            !libc::WIFEXITED(status)
        }
    }
}
```

Since we can now poke at registers we should not poke at, without crashing, we can try observing some things we should not. For example, we can use this to prove that the privileged register, c1, is indeed privileged:

```rust
#[test]
fn c1_is_privileged() {
    assert!(faults(|| unsafe { asm!("mcr p14, 7, {v}, c1, c0, 0", v = in(reg) 0) }));
}
```

We can also show that if we try to write to the non-existent register c4, it will fault.

```rust
#[test]
fn c4_does_not_exist() {
    assert!(faults(|| unsafe { asm!("mcr p14, 7, {v}, c4, c0, 0", v = in(reg) 0) }));
}
// test c4_does_not_exist ... FAILED
```

Huh? What do you mean, we can write to c4? What?

We cannot read from it - reading faults, but writing does not.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)Or c4 is privileged, and can only be read from kernel mode. You may wonder: why did you not check if it is readable from kernel mode? Well, you see, my dear reader, I considerately decided to leave something for other people to discover. And I totally didn't want to avoid the pain of having to write a Linux kernel driver, and handle invalid instructions in kernel mode.

Maybe ARM skimped on a few transistors, and made writing to the non-existent register c4 not fault. Let's try writing to c5.

```rust
#[test]
fn c5_does_not_exist() {
    assert!(faults(|| unsafe { asm!("mcr p14, 7, {v}, c5, c0, 0", v = in(reg) 0) }));
}
// test c5_does_not_exist ... ok
```

Oh, writing to c5 does fault.

Let's go crazy - write to and read from every single register, and note down the results.

```
c0: read ok,     write ok
c1: read faults, write faults
c2: read faults, write ok
c3: read faults, write ok
c4: read faults, write ok
c5: read faults, write faults
...
c15: read faults, write faults
```

Every single other non-existent register faults.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)Writing to c0 works, and seems to do nothing. But it has an important role later. Only the registers which have been previously documented (apart from the privileged c1), and this weird c4 thing, do not.

We may have another register.

## The mysterious c4

## Throwing garbage at c4

What do you usually do when you discover an unknown piece of hardware? You throw garbage at it until it does something interesting.

Let's first try writing every single 32-bit value to that register.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)Testing all 2^32 × 2^8 combinations on an older Raspberry Pi would take forever. What I did instead is let this run, and stop at the first observed difference in behavior. That happened way quicker. Turns out, only the bottom 16 bits matter, and the top 16 bits do nothing. Nothing seems to happen on its own.

Then, execute a whole bunch of garbage - every possible Java bytecode, with a value set in this register, and see what happens.

```rust
'search: for value in 0..=u32::MAX {
    for opcode in 0..=255_u8 {
        if run_with_c4(value, opcode) != run_with_c4(0, opcode) {
            let change = describe_change(value, opcode);
            println!("c4 = {value:#x} changes opcode {opcode:#x}: {change}");
            break 'search;
        }
    }
}
```

This obviously took some time, but a moment later:

```
c4 = 0x4000 changes opcode 0xd0: its own handler -> null reference trap!
```

C4 did not change the behavior of any of the instructions we knew existed. But with `0x4000` written to it, opcode `0xd0` suddenly stops going to its own handler, and throws a null reference exception instead.

`0xd0`? That is not a known Java opcode.

## 0xd0: a field load

If it fails with a null reference exception, let's try giving it a non-null value.

```rust
impl Jvm {
    fn set_c4(&self, value: u32) {
        unsafe { core::arch::asm!("mcr p14, 7, {v}, c4, c0, 0", v = in(reg) value) };
    }
}

// A buffer with some recognizable words of data...
let mut data = [
    0xAAAA_0000_u32, 0xAAAA_0001, 0xAAAA_0002, 0xAAAA_0003,
    0xAAAA_0004, 0xAAAA_0005, 0xAAAA_0006, 0xAAAA_0007,
];
// ...and a pointer to it, stored in the local variable 0.
let object = [data.as_mut_ptr() as u32];
jvm.locals[0] = object.as_ptr() as u32;

jvm.set_c4(0x4000);
let result = jvm.run(&[ALOAD_0, 0xd0, 0x00, 0x00, IRETURN]);
println!("{result:#x}");
// 0xaaaa0004
```

Instead of reading the null value, it seems to return something. But we do not yet know what, or why.

### How long is it?

Java opcodes, like x86-64 instructions, can be variable length. This is useful - for example, loading a constant may require another field of 1 byte, or 2 bytes.

The problem is: how the hell do we tell how long this bytecode is?

Here we can take inspiration from prior art. For example, the [sandsifter](https://github.com/xoreaxeaxeax/sandsifter) program. It was a [fascinating piece of research](https://www.youtube.com/watch?v=KrksBdWcZgQ) into discovering unknown x86-64 instructions, in which the researcher, Christopher Domas, placed an instruction at the very edge of a page.

If there was a page fault, that would imply that the processor read that byte. We can place our instruction closer and closer to the end of a page - if the instruction fetches a byte from the unmapped page, we will get a fault.

Jazelle has a little twist here, though. If the bytes it cannot fetch are the instruction's operands, it does not fault. Instead, it jumps to a special handler - entry 261 of our table, the one Hackspire describes as "prefetch abort occurred in middle of instruction". Either way, it tells us that it wanted that byte.

![A diagram of 0xd0 placed right before an unmapped page, with 1, 2 or all 3 of its bytes mapped. If some bytes are missing, we end up in handler 261. If all 3 are there, the next bytecode faults instead.](https://fractalfir.github.io/images/jazelle/page_edge.png)

```rust
for mapped in 1..=3 {
    // Put the first `mapped` bytes of our bytecode right before an unmapped page.
    let code = place_before_guard_page(&[0xd0, 0x00, 0x00], mapped);
    // Where did we end up?
    println!("{mapped} byte(s) mapped: {}", run_and_describe(code));
}
// 1 byte(s) mapped: handler 261, Java PC at +0  <- 0xd0 is missing its operands
// 2 byte(s) mapped: handler 261, Java PC at +0  <- still missing one!
// 3 byte(s) mapped: segfault,    Java PC at +3  <- 0xd0 is done, the next bytecode faulted
```

Let's see how long this bytecode is - 3 bytes.

We know that the first byte is `0xd0`, but we do not know what the other bytes do, or what data it references, because it pops a pointer, and then it does something with that pointer. That is how we got the null reference exception, and that is how we know that it reads some data.

We can use the same dumb approach to tell at what offset that happens.

```rust
for operand in 0..4 {
    let result = jvm.run(&[ALOAD_0, 0xd0, operand, 0x00, IRETURN]);
    println!("operand {operand}: loaded word {}", result & 0xffff);
}
// operand 0: loaded word 4
// operand 1: loaded word 5
// operand 2: loaded word 6
// operand 3: loaded word 7
```

When you look at that, it seems that the default offset is 4 words (16 bytes), and by increasing the value in the byte after the opcode, we can change where the data is read from.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)The default field offset of 4 comes from c3's initial power-on value, which on the Raspberry Pi seems to be `0x00340BA4`. The field offset is in bits 3 to 0.

I don't know about you, but what this bytecode looks like to me is: we check if some pointer is not null,

```rust
let handle = stack.pop() as *const *const u32;
if handle.is_null() {
    return null_reference_trap();
}
```

follow it to the object's data,

```rust
let object = *handle;
```

and then load something at a constant, fixed offset from there.

```rust
// c3 bits 3:0 (4 words at power-on), plus the operand byte.
let offset = c3.field_offset() + bytecode[1] as usize;
stack.push(*object.add(offset));
```

This is a field load.

### The useless byte

However, the very last byte seems inert. Whatever the hell I put in it, it does not matter.

```rust
for last in 0..=255 {
    assert_eq!(jvm.run(&[ALOAD_0, 0xd0, 0x00, last, IRETURN]), 0xaaaa0004);
}
// No matter what we put here, nothing changes.
```

The value of that byte seems ignored - the hardware does not care for it. Which begs the question: why? Why would you have a bytecode that is 3 bytes long, only to ignore the very last byte?

This confused me for a while, but it is an important clue for puzzling out what is going on here later.

![A diagram of what 0xd0 does. It follows the handle to the object, reads the field 16 + 4N bytes in, and pushes it onto the stack.](https://fractalfir.github.io/images/jazelle/op_d0.png)

## Cockroaches

We have discovered one unknown opcode and one unknown register in an obscure 2000s extension to ARM processors. It may seem prudent to sit here, and bask in the glory of discovering new facts about hardware that nobody cares about anymore.

![Math Deer, surrounded by cockroaches](https://fractalfir.github.io/images/math_deer/math_deer_cockroaches.png) But hidden behavior is like cockroaches. When you see one cockroach, there are probably 2. And if there are 2, there are probably 3. And if there are 3, you probably have an infestation.

We now know that the register c4 can be programmed with a specific value to enable this one opcode. Let's try more values.

```
c4 = 0x4000 changes opcode 0xd0: its own handler -> null reference trap!
c4 = 0x4400 changes opcode 0xd1: its own handler -> null reference trap!
c4 = 0x4800 changes opcode 0xd2: its own handler -> null reference trap!
c4 = 0x4c00 changes opcode 0xd3: its own handler -> null reference trap!
```

The values `0x4000`, `0x4400`, `0x4800` and `0x4c00` all enable an opcode - `0xd0`, `0xd1`, `0xd2` and `0xd3`. But those opcodes are all identical in behavior.

I was not discovering separate opcodes. It seems to me like we can enable the same opcode in one of 4 places, or rather, multiple copies of it, which is odd. Let's put that aside for now.

Let's try other values.

```
c4 = 0x5001 changes opcode 0xd4: its own handler -> null reference trap!
```

Oh, another instruction switches to a null reference exception. We have 2 unknown opcodes.

## 0xd4: a field store

What can we know about this new opcode, `0xd4`? From our length measurements, we can tell it is 3 bytes long.

We can also tell something else - the change in the stack size after this opcode is -2.

Why does the change in the stack size matter? Each opcode in Java pops and pushes a certain number of values. For example, an add instruction pops 2 values, and pushes 1.

```
iadd:      [a, b] -> [a + b]      net: -1
```

A constant instruction pops no values, and pushes 1 value.

```
iconst_1:  []     -> [1]          net: +1
```

An object field load will pop 1 value, and push 1 value, so its net effect is 0.

```
0xd0:      [obj]  -> [obj.field]  net:  0
0xd4:      [?, ?] -> []           net: -2
```

While the net effect may not necessarily tell us everything about what arguments an instruction takes, it does tell us that it likely pops 2 values, and pushes nothing.

If we run it, we do not see any change in the lower values on the stack, and we do not see any new value on it, which is a hint that it does not push anything. We also know that its first argument is an object pointer.

If we change the second argument, and later look at the buffer that we pointed this instruction at, we will see that it does the opposite of our field load. It sets the value from the stack at that particular offset.

```rust
jvm.locals[1] = 0xBEEF;
jvm.set_c4(0x5001);
for operand in 0..2 {
    jvm.run(&[ALOAD_0, ILOAD_1, 0xd4, operand, 0x00, ICONST_0, IRETURN]);
}
println!("{data:x?}");
// [aaaa0000, aaaa0001, aaaa0002, aaaa0003, beef, beef, aaaa0006, aaaa0007]
```

So we have siblings - a field load, and a field store.

Once again, the second operand byte is inert. Which is telling, because for both our field loads and our field stores, there is a padding byte that the hardware does nothing with.

![A diagram of what 0xd4 does. Same as 0xd0, but it pops a value from the stack, and stores it in the field.](https://fractalfir.github.io/images/jazelle/op_d4.png)

## 0xd8 and 0xdc: wide loads and stores

The very next instruction that we discover seems eerily similar to the previous two. It also fails with a null reference exception, because we have a zero on top of the stack. It is also 3 bytes long.

It has a different stack effect. Our field load would pop the reference from the stack, and push the loaded field onto the stack. But this instruction has a net effect of +1 - it pushes 2 words.

```
0xd0:  [obj] -> [field]         net:  0
0xd8:  [obj] -> [field, field]  net: +1
```

Let's run it on the same test object as we ran our field load on, and let's see how much data it fetches from memory, by moving the object's data closer and closer to an unmapped page.

```rust
// Our object's data, placed so that word 4 is the very last mapped word.
let data = place_before_guard_page(&data, 5);
// Writes to c4 add up: this enables both 0xd0 and 0xd8.
jvm.set_c4(0x4000 /* 0xd0 */);
jvm.set_c4(0x6002 /* 0xd8 */);
jvm.run(&[ALOAD_0, 0xd0, 0x00, 0x00, IRETURN]); // fine: reads word 4
jvm.run(&[ALOAD_0, 0xd8, 0x00, 0x00, IRETURN]); // Segmentation fault: it wants word 5 too!
```

It loads 8 bytes - 2 words.

We effectively have a narrow load of 4 bytes, and then we have a wide load of 8 bytes. This is a wide Java field load.

You may see where this is going, because there is a certain symmetry here. I would wager that the very next opcode will be a store of 8 bytes.

And its effect? It pops 3 words - the pointer, and the 2 words it stores to the object.

```
0xd4:  [obj, value]        -> []  net: -2
0xdc:  [obj, value, value] -> []  net: -3
```

Yep, we have a wide store.

All of this matters, because it implies that, contrary to what you would expect, Jazelle can accelerate object instructions, if you program it right.

No, those are not the normal Java object instructions. They are in a weird place. But they can be accelerated.

Let's continue going over the other discovered values.

![A diagram of what 0xd8 and 0xdc do. They work just like 0xd0 and 0xd4, but move 2 words at a time.](https://fractalfir.github.io/images/jazelle/op_d8.png)

## 0xe0, 0xe4 and 0xe8: constant loads

Let's go to the instruction `0xe0`. My measurements revealed something new here. It is the first instruction which is only 2 bytes long, and its stack effect is simple - it adds a single value to the stack.

```
0xe0:  [] -> [value]  net: +1
```

When I first ran this instruction, it faulted on an address that seemed to be based on some value. When I looked at the registers in GDB, I discovered that this particular fault address was based on the register `r8`.

```
Program received signal SIGSEGV, Segmentation fault.
(gdb) info registers
r5             0x30800             198656
r6             0x31000             200704
r7             0x31100             200960
r8             0x13370000          322371584
pc             0xb6ffb000          0xb6ffb000
cpsr           0x81000010          -2130706416
(gdb) p/x $_siginfo._sifields._sigfault.si_addr
$1 = 0x13370008
(gdb) x/3xb $pc
0xb6ffb000:	0xe0	0x02	0xac
```

After I placed a proper value in it, it seemed to be reading `r8 + index * 4`, the index here being the instruction's operand byte.

This is a big hint, because it is a read from a table, which is storing a constant. People who know Java well may have heard of something called the Java constant pool.

Java bytecode has to store things like references to constant strings, or values like doubles, and so on. The thing is, where do you store them? Java bytecode does not store them directly in the bytecode. Instead, it stores them in something called the class's constant pool, which holds strings, method descriptors, and so on.

This instruction most likely reads a value from that constant pool.

Let's finally give our tiny JVM a constant pool, and try it out.

```rust
// enter_jazelle gains one line, handing our constant pool to Jazelle:
//     "ldr r8, [r0, #12]", // r8: the constant pool
jvm.constant_pool[2] = 0xC0FFEE;
jvm.set_c4(0x8004 /* 0xe0 */);
assert_eq!(jvm.run(&[0xe0, 0x02, IRETURN]), 0xC0FFEE); // constant #2
```

It has 2 siblings, both 3 bytes long, with a 16-bit index. Surprisingly, this index is big-endian.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)This is surprising to somebody familiar with ARM CPUs, which mostly tend to run in little-endian mode, and the Raspberry Pi is no exception. However, people more familiar with Java may know that many Java formats are specified to be big-endian. One of them fetches 4 bytes, and the other fetches 8.

```rust
jvm.constant_pool[5] = 0xBEEF;
jvm.set_c4(0x9005 /* 0xe4 */);
// The index is big-endian: 0x00, 0x05 means constant #5, not #0x500.
assert_eq!(jvm.run(&[0xe4, 0x00, 0x05, IRETURN]), 0xBEEF);
```

```
0xe0:  1-byte index   [] -> [value]         net: +1
0xe4:  2-byte index   [] -> [value]         net: +1
0xe8:  2-byte index   [] -> [value, value]  net: +2
```

All of them together seem to be analogs of specific Java instructions, `ldc`, `ldc_w` and `ldc2_w`, which load constants from the constant pool. That implies that they are indeed reads from the constant pool.

![A diagram of the constant loads. 0xe0 and 0xe4 push constant pool entry N onto the stack, and 0xe8 pushes 2 words from the pool.](https://fractalfir.github.io/images/jazelle/op_e0.png)

## 0xec and 0xf0: statics

On to the last two opcodes I have discovered. `0xec`. Let's get the facts out of the way quickly. It is once again 3 bytes, and it pushes one value on top of the stack.

```
0xec:  2-byte index  [] -> [value]  net: +1
```

But its memory access pattern is unusual. First, it reads the indexed element of the constant pool, just like our constant pool loads did.

What it does later is odd. It will take a pointer from there, and offset it by some value. At boot, this value is initially 40 bytes. I later found it can be configured via bits 7-4 of the register `c3`. It then reads another pointer from that offset, and finally reads the value this second pointer points at, and pushes that on top of the stack.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)`0xec` and `0xf0` do not do null checks - a null static pointer just segfaults, instead of going to a handler. As I later figured out, this value is written by the JVM as it quickens a bytecode, so it makes no sense to null check it. It is guaranteed to always be valid, provided your JVM implementation is correct and does not randomly put a null here. At that point, this is simply a bug in your JVM implementation. The hardware is not going to defensively protect against implementation bugs.

I was quite confused about this opcode for a bit, until I looked at its sibling, `0xf0`, which does the opposite operation. It writes to that particular place.

```
0xf0:  2-byte index  [value] -> []  net: -1
```

```rust
// Our static field.
let mut value: u32 = 0x57A71C;
// The structure the constant pool points to...
let mut statics = [0u32; 16];
// ...with a pointer to the static 40 bytes in.
statics[10] = &mut value as *mut u32 as u32;
jvm.constant_pool[3] = statics.as_ptr() as u32;
// c3 bits 7:4 - static offset, 10 words
jvm.set_c3(0x0034_0BA4);
jvm.set_c4(0xb007 /* 0xec */);
assert_eq!(jvm.run(&[0xec, 0x00, 0x03, IRETURN]), 0x57A71C);
```

It may seem like a strange opcode. It reads an index into the constant pool,

```rust
// The index is big-endian.
let index = u16::from_be_bytes([bytecode[1], bytecode[2]]) as usize;
```

reads a pointer from the constant pool,

```rust
let statics = constant_pool[index] as *const u32;
```

and then reads another pointer from there,

```rust
// c3 bits 7:4 - 10 words at power-on
let field = *statics.add(c3.static_offset()) as *mut u32;
```

only then reading that value.

```rust
stack.push(*field);   // 0xec - load the static
*field = stack.pop(); // 0xf0 - store to the static
```

This to me seems like the shape of a static access. We first get a pointer to a structure from the constant pool, presumably some sort of a description of a static, and then the static itself.

![A diagram of the static opcodes. Constant pool entry N points to a block, and 40 bytes into that block is a pointer to the static. 0xec pushes the static onto the stack, and 0xf0 stores to it.](https://fractalfir.github.io/images/jazelle/op_ec.png)

## Quickening

Now that we have every opcode out of the way, there are a few questions that are still open.

```
opcode  c4 value  length  stack effect               what it does                   quickened version of
0xd0    0x4000    3       [obj] -> [value]           load a field                   getfield
0xd4    0x5001    3       [obj, value] -> []         store a field                  putfield
0xd8    0x6002    3       [obj] -> [value, value]    load a wide field              getfield (long/double)
0xdc    0x7003    3       [obj, value, value] -> []  store a wide field             putfield (long/double)
0xe0    0x8004    2       [] -> [value]              load a constant, 1-byte index  ldc
0xe4    0x9005    3       [] -> [value]              load a constant, 2-byte index  ldc_w
0xe8    0xa006    3       [] -> [value, value]       load a wide constant           ldc2_w
0xec    0xb007    3       [] -> [value]              load a static                  getstatic
0xf0    0xc008    3       [value] -> []              store a static                 putstatic
```

First of all, why do we get 9 kinds of opcodes that are not mapped to any real Java bytecode? Those are not Java ops. Those are values in the reserved/unused range of the Java virtual machine. They seem similar to some Java operations, but they are not quite what those operations are. For example, the real `putfield` or `getfield` would look up the field from the constant pool, by a fairly involved process.

Once you put together that they are mirrored, simplified versions of real Java bytecodes, and that they have a size identical to those bytecodes, it all clicks. For example, `putfield` and `getfield` have a size of 3, and their mirror counterparts, which we have discovered, also have a size of 3, but have an unused byte.

![Math Deer, running really fast](https://fractalfir.github.io/images/math_deer/math_deer_quickening.png) You see, all of this is related to something called Java bytecode quickening. The very loose idea is that a JVM can replace a part of the bytecode with an internal, faster version of it.

For example, suppose it has already gone through the lengthy process of resolving the offset of a field once. Why would you not want to cache that? Caching it will bring you better performance. And where could you cache it? The easiest place to cache it is the opcode itself.

You replace a known opcode, such as `getfield` or `putfield`, with its quickened version, which, instead of having an index into the constant pool, just has an offset to that field. Since your Java virtual machine has already done all of the resolution and checking, this is a safe optimization that allows your interpreter to run faster.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)While quickening may not be immediately familiar to people without a more in-depth knowledge of the inner workings and history of Java, the technique is actually pretty old. It was first described in the [first edition of the JVM spec](http://web.archive.org/web/19990204041409/http://java.sun.com:80/docs/books/vmspec/html/Quick.doc.html) in 1996. This is the reason why I recognized those opcodes as quickening with relative ease. I was already familiar with runtimes using similar techniques, so this was basically just pattern matching what I observed.

```rust
// `getfield #7` - look up the field in constant pool entry 7.
let mut code = [ALOAD_0, GETFIELD, 0x00, 0x07, IRETURN];

// The JVM resolves entry 7 once, and finds the field at offset 1...
fn quicken_getfield(code: &mut [u8], pc: usize, field_offset: u8) {
    assert_eq!(code[pc], GETFIELD);
    // ...and replaces the instruction with its quickened version.
    code[pc..pc + 3].copy_from_slice(&[0xd0, field_offset, 0x00]);
}
quicken_getfield(&mut code, 1, 1);
assert_eq!(code, [ALOAD_0, 0xd0, 0x01, 0x00, IRETURN]);

jvm.set_c4(0x4000 /* 0xd0 */);
jvm.run(&code); // the field load now runs in hardware
```

![A diagram showing getfield being quickened. The bytes 2A B4 00 07 AC turn into 2A D0 01 00 AC - the constant pool index gets replaced by the field offset, and a padding byte.](https://fractalfir.github.io/images/jazelle/quickening.png)

And here's the kicker. While the hardware could not run the complicated, original versions of those opcodes, which would require a lot of lookups, it very much can run simple offsets or simple indexing.

What I theorize happens here is: when a Jazelle-capable JVM, which knows about this hidden configuration register and those hidden opcodes, loads a class file, it can replace those opcodes with their quickened versions.

This is also why all of those opcodes come in those weird blocks of 4 mirror opcodes - what the register allows the JVM to do is enable a specific opcode value to be one of those quickened opcodes. This way, each JVM can select one of many places for a specific opcode. It allows them to avoid clashes with their own internal opcodes.

![The same flowchart of Jazelle execution, with one extra check. If the CPU can](https://fractalfir.github.io/images/jazelle/bytecode_flow_c4.png)

This is what the c4 values we have found actually mean:

![A diagram of the c4 register. Bits 15 to 10 pick the opcode (minus 0xc0), and bits 3 to 0 pick the kind. Everything else is unused.](https://fractalfir.github.io/images/jazelle/c4_layout.png)

```
0x4000 = opcode 0xd0, kind 0 (field load)
0x5001 = opcode 0xd4, kind 1 (field store)
0x8004 = opcode 0xe0, kind 4 (constant load)
```

The kind must match `(opcode - 0xd0) / 4`. Otherwise, the write is silently ignored, because only those 4 specific opcodes can be of that specific kind.

![A grid of all 36 quickened opcodes, from 0xd0 to 0xf3. Each of the 9 kinds gets 4 copies, in a column.](https://fractalfir.github.io/images/jazelle/opcode_grid.png)

There are some other quirks, too. For example, each subsequent write to `c4` just enables another bytecode. However, as an astute reader, you might notice that this is slightly problematic. If each write to `c4` just enables another bytecode, then it seems like there is no way to disable previously enabled bytecodes.

I have mentioned that the register `c0` is writable. And it turns out writing to it has the desired effect here - it just resets the state of `c4`. The actual value written does not matter, though. This was quite useful when testing the behavior of `c4` opcodes. You could enable them one by one, and analyze the results.

## Completing the puzzle

![Math Deer, standing inside a puzzle piece](https://fractalfir.github.io/images/math_deer/math_deer_puzzle_r.png) And there you have it. Mystery solved - a 25-year-old hardware accelerator, now finally mapped. There are no more configuration encodings, at least on my Raspberry Pi.

Well, the story has one more twist. I went through quite a bit of effort researching Jazelle on the hardware I would actually test it on. I read the spec for the specific CPU my Pi uses. I read the open source Hackspire documentation. And I assumed that is all there is to it.

However, there is one place where this register is actually documented. In the [Cortex-A9 manual](http://courses.washington.edu/mengr477/resources/DDI0388E_cortex_a9_r2p0_trm.pdf), ARM does mention the register, and gives it a name and a purpose. What it will not explain is what those opcodes do.![](https://fractalfir.github.io/images/math_deer/math_deer_peek.png)You may wonder what ARM documents about this register, and how I missed it. It is documented inconsistently, and missing from some manuals. In the manuals it is described in, we get its name, the "Jazelle Configurable Opcode Translation Table Register", and a description saying its bottom 16 bits enable additional bytecodes, somehow. While the manual describes there being opcodes and a format to enable them, it does not specify what the opcodes actually are or what they do. To my knowledge, this is the only description of it online.

The documentation also specifies there should be 10 operations. However, I was unable to enable the 10th operation no matter what I tried. No configuration value enabled it on my Raspberry Pi.

```rust
// Try kind 9 at every opcode the Cortex-A9 manual allows (0xcb-0xfd)...
for opcode in 0xcb..=0xfd {
    jvm.set_c4(((opcode - 0xc0) << 10) | 9);
}
// ...nothing changes.
```

I suspect the Pi does not have a 10th operation, and you do have to keep in mind that I am looking at a specification of a completely different CPU here, simply because none of this is documented for the Pi.

For the curiously inclined, I have placed the source code needed to play around with the quickened opcodes [here](https://github.com/FractalFir/jazelle_demo).

I hope you have enjoyed going with me on this little journey, and reading into an obscure piece of hardware. If that was all you cared for, then I suppose it's goodbye.

## Code as Art

If you are at all familiar with my work, you know that I tend to make silly, stupid, or weird things. I tried [compiling Rust to .NET bytecode](https://fractalfir.github.io/generated_html/rustc_codegen_clr_v0_0_1.html), I tried [compiling Rust to C](https://fractalfir.github.io/generated_html/cg_clr_odd_platforms.html), I [ran Rust on TempleOS](https://www.reddit.com/r/rust/comments/1jp9227/media_rust_compiled_to_holly_c_running_on_templeos/), and now I am working on an obscure Java accelerator from 25 years ago that nobody cares about.

And if you say that is useless, I will answer: yes, it is true. This is useless. And that's the point. It is meant to be useless.

![Math Deer at an easel, painting code](https://fractalfir.github.io/images/math_deer/math_deer_painting_r.png) You see, I feel that code is art. When an artist paints a landscape, they do not necessarily do it because they want to create a photo of what they see before them. They could just use a camera. They do it because it is fun, and to express themselves.

And I feel, in a way, writing code like this, and solving puzzles like this, is also just fun. Nowadays, as technology evolves further and further, I feel like this is the part of software engineering which brings me the most joy. Sure, I love tackling complex problems, and feeling like my work matters, but that is not all there is to software engineering.

This is my little manifesto. We should all take a step back from how important software is nowadays, and take inspiration from the demoscene of all those decades ago. People back then wrote code fitting in kilobytes of RAM, not because anybody would pay them even $1 for it, but simply because it was cool, because it was fun, and because it was something they could be proud of.

And I feel, even though things like Jazelle do not end up mattering, we need to sometimes accept that, and decide: today, I am going to write something stupid, silly, and useless, and show it to the world.
