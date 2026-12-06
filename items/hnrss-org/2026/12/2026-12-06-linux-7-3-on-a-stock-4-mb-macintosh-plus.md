---
title: Linux 7.3 on a stock 4 MB Macintosh Plus
link: https://github.com/ActionRetro/nugget-linux
source: hnrss-org
published: 2026-12-06T00:37:45Z
updated: 2026-12-06T00:37:45Z
first_seen: 2026-12-06T08:44:46.224212252Z
authors:
- hochmartinez
content: extracted
html: 2026-12-06-linux-7-3-on-a-stock-4-mb-macintosh-plus.html
remote_preview:
  url: https://opengraph.githubassets.com/501000212a3feabb5b13a9079867e33b81d597775f9c289f166877f0ac607c1e/ActionRetro/nugget-linux
  alt: 'Mainline Linux on a stock 4 MB Macintosh Plus, from floppies: a shell, networking and a desktop - ActionRetro/nugget-linux'
---

[![Nugget Linux on a Mac Plus (video)](https://camo.githubusercontent.com/edc5b09dc3c868408fec1914c60e2a990bb4ce4e4fe3cfb2aecb4b0d2a5a3c8d/68747470733a2f2f696d672e796f75747562652e636f6d2f76692f36365675343271665756342f6d617872657364656661756c742e6a7067)](https://youtu.be/66Vu42qfWV4)

Mainline Linux on a stock Macintosh Plus: a 68000 at 7.83 MHz with no MMU, 4 MB of RAM, booting from 800K floppies. It has a shell, networking and a small desktop with a mashup of Mac, Lisa and NeXT styling.

[![Nugget Linux](https://github.com/ActionRetro/nugget-linux/raw/master/nugget-penguin.png)](https://github.com/ActionRetro/nugget-linux/blob/master/nugget-penguin.png)

## What you need

- A Macintosh Plus with 4 MB of RAM. The boot disk checks for this and stops with a message if there's less.
- An 800K floppy drive. A second (external) drive makes installing easier; a Floppy Emu works as either drive.
- For networking (optional), either:
  - an Asante EN/SC SCSI Ethernet adapter, or
  - SLIP over a serial cable on the printer port.

## The disks

There are two ways to run it:

| Disks                                         | What you get                                                                          |
| --------------------------------------------- | ------------------------------------------------------------------------------------- |
| `linux-plus.dsk`                              | One 800K floppy: boot the Mac into a BusyBox shell from a single disk. No networking. |
| `linux-plus-set.dsk` + `linux-plus-set-2.dsk` | Two 800K floppies: full desktop with networking. Boot disk 1; it asks for disk 2.     |

The networking kernel is too big for one floppy, which is why the desktop needs two disks.

Write the images to 800K floppies, or load them in a Floppy Emu, and boot the Plus from disk 1. Once it's running, `nuggetinstall` at the shell, or the NuggetInstall app on the desktop, copies the disks onto blank floppies.

At the shell, type `desktop` to start the desktop (on the two-disk set). For Ethernet, `eth-up 192.168.1.250` (your own address) or the Network control panel on the desktop.

## The desktop

The Nugget Advanced Desktop System (NADS) is a custom ultra-light desktop environment built on Nano-X (Microwindows) with a window manager and file manager written for the Plus. It has:

- a Finder-like file manager that reads and writes Mac (HFS) floppies, a menu bar, and a RAM disk
- Terminal, NugEdit (a text editor), Calculator, Eyes, NugMon (a system monitor), Doubles, Floppy Saver, NuggetInstall, and the Network, Settings and Wallpaper control panels
- the Plus ROM's own Chicago font and cursors

Settings saved from the desktop go in a `NugPrefs` folder on a Mac floppy and come back when that disk is inserted.

The released two-disk set also includes FrogSurf, a web browser that uses FrogFind. FrogSurf's source isn't in this repository; a build from this source has Landmine in its place.

See [desktop/README.md](https://github.com/ActionRetro/nugget-linux/blob/master/desktop/README.md) for how the desktop works.

## Building

The build runs in Docker. On macOS the Linux kernel tree needs a case-sensitive volume.

1. Build the image and the toolchain (crosstool-ng, m68k uClinux with uClibc-ng and elf2flt):

   ```shell
   docker build -t macplus-build docker
   docker run --rm -v macplus-xtools:/home/build/x-tools -v macplus-work:/home/build/work \
     -v $PWD/docker:/scripts macplus-build /scripts/build-toolchain.sh
   ```

2. Get the third-party sources into the places the build expects, and apply our patches:
   - `src/linux`: [crmaykish/mackerel-linux](https://github.com/crmaykish/mackerel-linux) at commit `4fa7985a3` (Linux 7.3.5), plus `patches/linux-7.3.5-macplus.patch`
   - `desktop/microwindows`: [ghaerr/microwindows](https://github.com/ghaerr/microwindows) at `3b20527`, plus `desktop/microwindows.patch`
   - `hfs/hfsutils-3.2.6`: hfsutils 3.2.6 (see [hfs/README.md](https://github.com/ActionRetro/nugget-linux/blob/master/hfs/README.md)), plus `hfs/hfsutils.patch`
   - BusyBox is downloaded by the build.
3. A Python with machfs, for writing HFS: `python3 -m venv .venv && .venv/bin/pip install machfs`
4. Build:

   ```shell
   ./make-floppy.sh plus        # floppy/linux-plus.dsk
   ./make-floppy.sh plus set    # floppy/linux-plus-set.dsk and -set-2.dsk
   ```

   `./make-floppy.sh mame [set]` builds the same disks for the MAME emulator, whose serial clock differs. The `mame/` directory has the test scripts.

## Where things are

| Directory   | What's in it                                                                                                                |
| ----------- | --------------------------------------------------------------------------------------------------------------------------- |
| `patches/`  | The kernel changes: the Mac Plus platform, the floppy (IWM), serial, SCSI Ethernet, keyboard, mouse and framebuffer drivers |
| `floppy/`   | The boot blocks, the second-stage loader, and the disk image writer                                                         |
| `userland/` | The BusyBox configuration and patches, and our own commands (`nuggetinstall`, `eth-up`, `fetch` ...)                        |
| `desktop/`  | The desktop: our apps and our changes to Microwindows                                                                       |
| `hfs/`      | Mac disk support (libhfs) and Floppy Saver                                                                                  |
| `docker/`   | The build image and toolchain                                                                                               |
| `mame/`     | Emulator tests and profiling scripts                                                                                        |
| `asante/`   | Notes from working out the Asante EN/SC's protocol                                                                          |
| `slip/`     | A SLIP gateway for testing networking                                                                                       |

## Credits

- The 68000 port this started from is Colin Maykish's [Mackerel-08](https://github.com/crmaykish/mackerel-linux).
- Linux, BusyBox, uClibc-ng, Microwindows (Nano-X) and hfsutils are the work of their authors, under their own licenses.

## Notes

Developed using Claude.

## License

Our own code is under the GNU General Public License, version 2: see [LICENSE](https://github.com/ActionRetro/nugget-linux/blob/master/LICENSE). The kernel and BusyBox changes are GPL-2.0 as those projects are. Third-party code keeps its own license.
