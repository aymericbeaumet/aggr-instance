---
title: 'Why you can''t just run a newer OS on your phone (or: Device trees considered harmful)'
link: https://sporks.space/2026/12/28/why-you-cant-just-run-a-newer-os-on-your-phone-or-device-trees-considered-harmful/
source: lobste-rs
published: 2026-12-28T17:51:01Z
updated: 2026-12-28T17:51:01Z
first_seen: 2026-12-29T18:43:10.558313797Z
authors:
- sporks.space by calvin
labels:
- acpi
- android
- bios
- boot loaders
- device trees
- firmware
- hardware
- linux
- osdev
- technology
- uefi
- windows
summary: Comments
content: extracted
html: 2026-12-28-why-you-can-t-just-run-a-newer-os-on-your-phone-or-device.html
---

Ever wondered why you can’t just simply install a new version of Android on your phone? Or a different OS entirely? Ever owned a device that had at best one guy making questionable ROMs on XDA-Developers, or a half-finished (boots, nothing else) postmarketOS port? Unfortunately, there are complex reasons why. I’ll explain why that is and how it could be better.

## How we got here

While the kernel itself might be generic across devices, every device is different. The way the kernel knows about what devices being what and attached where is through a *device tree*. On your typical embedded device like a phone, this comes as part of the kernel, or is adjacent to it and loaded together in some cases.

The basic drivers to support an SoC or chipset also may not come as part of the kernel. On many systems, the vendor provides any required drivers (the lowest level of this is often called a board support package or hardware abstraction layer) to be used with a generic OS image. Linux doesn’t have a stable ABI for drivers, so external drivers are very specific to the kernel version. Effectively, this means drivers are usually included as part of the kernel. While Linux itself is the world’s largest collection of drivers, some vendors don’t want to contribute to upstream Linux kernel, so they provide their own downstream Linux forks. This means that one Linux kernel might not work on everything, or be specific to one device or SoC. Similarly, the boot chain (including the bootloader) also tends to be different between vendors.

This means that building a newer or different OS for a device is effectively a massive ordeal. For getting newer Linux to run, it involves porting the vendor’s kernel changes over. Even between other devices with the same SoC, while drivers may be solved, the device tree and bootloader work requires kernel work for each device, including a device tree. For porting another OS, the same issues apply for each device. This is not only a ton of duplicated work for vendors shipping the OS they intend to include on the device, but for anyone who wants to run an alternative OS, from a tweaked Android to upstream Linux with Nura (formerly postmarketOS), or something else entirely like NetBSD.

## It didn’t have to be this way (and it isn’t)

But on PCs, why isn’t this the case? The PC didn’t start as an open platform, but became so at first with slavish cloning of the original PC. As PCs became more powerful and more divergent, there was a mix of creating new standards (i.e. creating ACPI) and relying on older informal standards as a lowest common denominator (i.e. every graphics card still supporting VGA).

The other thing that makes PCs special is that their OSes and hardware are not developed in lockstep by the same company, which having a standard platform enabled. Apple might mandate what hardware and macOS works together, but Microsoft and the Linux ecosystem don’t have this luxury. This means that newer OSes must run on older hardware that wasn’t designed for it, et vice versa for older OSes on newer hardware. This leads to far less work for third-party OS vendors (in spite of the massive amount of permutations this sounds like), because not only are the basic drivers the same (so while more complex devices will require drivers, the OS will at least *work*), but the same installation image works on almost every machine. This means while some devices may require special attention, your device doesn’t need someone writing or porting a device tree for it for you *at minimum*.

How did the PC get to this point? Everything boots via UEFI (which has replaced the *very* long in the tooth BIOS completely), and discovers basic devices via ACPI. This removes the need for device trees, as the firmware for the hardware provides all the details a generic kernel needs to run. Even without special drivers for the hardware, many things will work in a lowest common denominator state, such as graphics and storage. Implementing drivers for Ethernet or WiFi (which would be shared across many devices) is an order of magnitude simpler getting it to boot in the first place.

It’s not completely perfect. Sometimes vendors ship sloppy or broken ACPI tables, but the work needed to handle “quirks” in an OS is far less than the effort needed to maintain what is effectively an Android fork for every device. The PC world also moves slower; things like notched screens would be hard to handle in a standard way (so that OSes can take advantage) without a specification for it. OEMs and ODMs also tend to be more conservative as a result, and won’t push new things that rely on coordination without Microsoft or Intel spoonfeeding it to them via standards and reference designs.

There is also the fact that UEFI is more complex, which provides more attack surface versus something designed holistically and minimally, such as iBoot, which has a sole purpose of loading the OS from internal storage. These tend to avoid implementing i.e. USB support or even user interfaces due to the complexity, and defer management to the OS that was booted. However, those holistic bootloaders tend to be designed together with the operating system and hardware, as those vendors consider loading a third-party operating system to be not supported or a very slim minority use case. UEFI, in spite of its flaws, has succeeded in decoupling operating systems from the platform they run on.

## How do we get out of this mess?

For Android devices, Google has recognized the mess this made. The fact every Android device was a fork made updating the Android ecosystem a huge ordeal. Years ago, they launched [Project Treble](https://android-developers.googleblog.com/2017/05/here-comes-treble-modular-base-for.html) to separate out the generic parts of Android out from vendor-hardware specific parts. While this did improve the Android update situation (to the point a generic Android image called a GSI could be deployed), the situation for the kernel and other low-level bits haven’t changed, so running non-Android (like Linux with an upstream kernel) is still a problem. Google is trying to further reduce device-specific issues that block updates via [Generic Kernel Images](https://source.android.com/docs/core/architecture/kernel/generic-kernel-image), and using [vendor hooks](https://lwn.net/Articles/1098493/) for customization and a stable ABI per kernel version. However, this might not help the upstream or third-party OS situation, unless they also adopt the Android kernel ABI. (As a side note, the stablizing blessed kernel versions and backporting to them is reminscient of Red Hat’s policy, where they end up with a modern kernel claiming to be and having the ABI of 2.6.32. Seems Red Hat was filling the market demand that upstream wouldn’t satisify.)

When Microsoft ported Windows to Arm devices, they required that the devices implement UEFI and ACPI (ARM calls this combination Server Base System Architecture, or SBSA). Requiring Windows support different bootloaders or provide a device tree for every device it would run on would be unsustainable, and Microsoft had the clout to force this on OEM preloads. Running Linux on Windows on Arm devices isn’t perfect, as Qualcomm has taken a lot of shortcuts (that need special-casing via, unfortunately, device trees on the Linux side), and they’ve also been been sloppy about upstreaming drivers (though they claim to improve this). In spite of this, it is much better than the Android world, and is moving in a better direction.

### Regulating?

One way to push this may be some form of industrial policy. For example, China has their own machines with domestic architectures (such as Loongson or Shunwei, but also homegrown x86 and ARM implementations), and even if they may be not your typical architecture, they all use UEFI and ACPI like a PC, some even using the reference EDK2 implementation seen elsewhere (Sometimes they use a domestic implementation, such as [Kunlun](https://www.kunluntech.com.cn/klbiosxl)). This means booting an OS on these is exactly like how it is on a PC – just boot any Loongson OS image on a Loongson system, and it should Just Work. I’m not aware of any specific regulation or edicts over firmware in China, so I suspect this is done through industry collaboration pushed by government direction.

If there isn’t a way to push industry towards some kind of solution on their own, then it may require forcing manufacturers to do the right thing. There is the [Own Your Phone initiative](https://www.ownyourphone.org) to try to get the EU to regulate on matters of right to repair ([which I’m skeptical about](https://sporks.space/2022/01/22/brief-thoughts-on-right-to-repair-issues-people-dont-think-about/)) and unblocking bootloaders. However, just unlocking bootloaders is a very partial solution for what they want. In practice with devices that have unlocked bootloaders, the majority still have little community based development and support around them, because the effort required to do so with downstream kernels and device trees sets up a huge barrier to entry and pointless busywork. This means many efforts are sustained only for a short time, or left abandoned half-finished, especially for less popular devices. Requiring devices use a standard platform for booting would make it much easier for developers when dealing with the very wide hardware market.

Even with that said, I’m still skeptical that regulation would result in ideal outcomes. It requires enforcement, adoption across multiple markets to matter, and the regulation could be poorly written by people who don’t understand the technical, social, or economic factors, and end up doing things like permanently locking in a specific technology that becomes outmoded (i.e. mandating UEFI specifically), rather than a general solution.
