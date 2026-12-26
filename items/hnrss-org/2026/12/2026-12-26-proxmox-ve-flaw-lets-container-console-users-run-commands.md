---
title: Proxmox VE flaw lets container console users run commands as root on the host
link: https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root
source: hnrss-org
published: 2026-12-26T17:35:31Z
updated: 2026-12-26T17:35:31Z
first_seen: 2026-12-26T23:33:28.972858890Z
authors:
- acossta
content: extracted
html: 2026-12-26-proxmox-ve-flaw-lets-container-console-users-run-commands.html
remote_preview:
  url: https://cdn.prod.website-files.com/673b71f0790aabf30bd30bf8/6b2cefd792fabb0f07da7750_6b2ceed6546054dde6a84bef_cve-2026-157312-cover.png
  alt: 'CVE-2026-157312: Proxmox VE console to host root. An arrow leads from a container''s terminal to spiceterm running as root on the Proxmox host. CVSS 9.9 Critical.'
---

On December 22, 2026, Proxmox released `spiceterm` 3.4.3 and `vncterm` 1.9.3 to fix five vulnerabilities in the programs behind the SPICE and noVNC consoles of Proxmox VE. This post covers **CVE-2026-157312**, an integer overflow in `spiceterm`, the terminal emulator that the host starts for a SPICE console. `spiceterm` runs as root on the host. A user who can open the console of a single container can send it an oversized screen size, corrupt its memory, and run commands as root on the host.

John Jean of Wargan found the flaw and reported it to Proxmox on December 17. The [advisory](https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/) describes running a command as root on two Proxmox VE 9.3 hosts, from an account limited to the console of one container. The researcher has not published the exploit. We compiled the `spiceterm` source from before and after the fix, reproduced the memory corruption, and confirmed that the fix stops it. We did not attempt code execution.

### At a glance

- **CVE:** CVE-2026-157312, one of five fixed by Proxmox advisory PSA-2026-00144-1
- **Severity:** CVSS 3.1 9.9, Critical (CVSS 4.0: 9.4, Critical). Both scores come from VulnCheck, which assigned the CVE. Proxmox's advisory gives no score.
- **Component:** `spiceterm`, which serves the SPICE console of containers and of the node shell
- **Impact:** code execution as root on the Proxmox VE host, from an account that can open one container's console
- **Affected:** `spiceterm` before 3.4.3
- **Fixed:** `spiceterm` 3.4.3, for Proxmox VE 9. Proxmox VE 8 reached end of support in August 2026, and we found no fixed package for it in the `pve-no-subscription` repository as of December 24, 2026.
- **What the attacker needs:** an account with `VM.Console` on a container, a shell in that container, and network access to the Proxmox VE API (port 8006) and the SPICE proxy (port 3128)
- **Exploited in the wild:** We found no reports as of December 25, 2026. CVE-2026-157312 is not in CISA's Known Exploited Vulnerabilities catalog.

## How the Bug Works

Containers and the node shell have no graphical screen. When a user opens one of them over SPICE, the host starts `spiceterm` to draw the terminal, with one root process per console.

[![Diagram of the attack path. An attacker with VM.Console on one container requests a SPICE console through the API on port 8006, sends a huge screen size through the SPICE proxy on port 3128, and prints text from the container's shell. The text is written past the buffer in spiceterm, which runs as root on the host.](https://cdn.prod.website-files.com/673b71f0790aabf30bd30bc5/6b2ceed63bd2ba45b4007d93_cve-2026-157312-01-attack-path.png)](https://cdn.prod.website-files.com/673b71f0790aabf30bd30bc5/6b2ceed63bd2ba45b4007d93_cve-2026-157312-01-attack-path.png)\
The attack path. Steps 2 and 3 are the ones that corrupt memory in `spiceterm`. [View full size](https://cdn.prod.website-files.com/673b71f0790aabf30bd30bc5/6b2ceed63bd2ba45b4007d93_cve-2026-157312-01-attack-path.png).

A SPICE client tells the server how large its window is with a `VD_AGENT_MONITORS_CONFIG` message. `spiceterm` passes the width and height from that message to `spiceterm_resize()` without checking them. That function rounds the values and hands them to two places:

```
void spiceterm_resize(spiceTerm *vt, uint32_t width, uint32_t height) {
    width = (width / 8) * 8;
    height = (height / 16) * 16;
    ...
    spice_screen_resize(vt->screen, width, height);

    init_spiceterm(vt, width, height);
```

The screen code limits the size to 2560 by 1440 pixels. The terminal code, `init_spiceterm()`, does not. It converts pixels to character cells, keeps 20 screens of scrollback, and allocates a buffer for all of it:

```
vt->width = width / 8;
vt->height = height / 16;

vt->total_height = vt->height * 20;
...
vt->cells = (TextCell *)calloc(sizeof(TextCell), vt->width * vt->total_height);
```

`vt->width` and `vt->total_height` are 32-bit integers, so a large enough size makes their product wrap around. The advisory's example is 563714472 by 1024 pixels:

1. The terminal becomes 70,464,309 columns wide and 1,280 lines long.
2. That is 90,194,315,520 cells, a number that needs 37 bits. Cut to 32 bits, it becomes 2,304.
3. `calloc()` allocates 2,304 cells, but the terminal still believes it has 70 million columns.

Every later bounds check compares against those huge dimensions, so it passes. Text printed to the console is then written past the end of the buffer. The attacker controls that text, because it comes from a shell in their own container.

[![Diagram of the overflow. A window of 563714472 by 1024 pixels needs 90,194,315,520 cells. calloc allocates 2,304 cells, but the bounds checks allow 70,464,309 columns, so text from cell 2,305 onward lands in other memory of the root process.](https://cdn.prod.website-files.com/673b71f0790aabf30bd30bc5/6b2ceed638bea8edcb17f93b_cve-2026-157312-02-cell-overflow.png)](https://cdn.prod.website-files.com/673b71f0790aabf30bd30bc5/6b2ceed638bea8edcb17f93b_cve-2026-157312-02-cell-overflow.png)\
The buffer uses the total cut to 32 bits, while the bounds checks use the full width. [View full size](https://cdn.prod.website-files.com/673b71f0790aabf30bd30bc5/6b2ceed638bea8edcb17f93b_cve-2026-157312-02-cell-overflow.png).

### What the attacker needs

- **Console access to one container.** The `VM.Console` privilege is enough, and the built-in `PVEVMUser` role includes it. `Sys.Console`, which opens the node shell, starts the same program.
- **A shell in the container.** The advisory lists this as a requirement. Its runs used root in the container.
- **Network access to ports 8006 and 3128.** The API on 8006 opens the console, and the SPICE session goes through the proxy on 3128. A provider that exposes only port 8006 does not expose this flaw to its customers.

### Which consoles are not affected

- **SPICE consoles of virtual machines.** QEMU serves these itself and never starts `spiceterm`.
- **xterm.js consoles.** Proxmox says these are not affected. xterm.js is the default viewer for containers, but that is not a mitigation: a user with `VM.Console` can request a SPICE console directly through the API.
- **noVNC consoles.** These use `vncterm`, which does not take its size from the client. `vncterm` has its own path to root, covered under "Who Is Exposed" below.

### The overflow dates back to 2013

Client-driven resizing was added to `spiceterm` in September 2013. At first, an assertion stopped the process if the requested size was above the maximum, then 2048 by 2048 pixels. On October 8, 2013, a commit titled ["remove unneeded assertion"](https://git.proxmox.com/?p=spiceterm.git;a=commit;h=ead260d74d2348610d190cba685fa66e95db2f7c) replaced that check with a limit inside the screen code only:

```
-    g_assert(height <= MAX_HEIGHT);
-    g_assert(width <= MAX_WIDTH);
     g_assert(height > 0);
     g_assert(width > 0);

+    if (height > MAX_HEIGHT)
+        height = MAX_HEIGHT;
+
+    if (width > MAX_WIDTH)
+        width = MAX_WIDTH;
```

The terminal kept receiving the original values. That change came before the first `spiceterm` package, released later the same month.

## What the Fix Changes

The fix is a single commit ([1a4035c](https://git.proxmox.com/?p=spiceterm.git;a=commit;h=1a4035ceb72160e2fe305219873e62e66bad511f)) that limits the size before anything uses it:

```
-    width = (width / 8) * 8;
-    height = (height / 16) * 16;
+    if (width == 0 || height == 0) {
+        return; // clients announce disabled monitors with a size of zero
+    }
+
+    // the size is requested by the client, keep it within what the screen supports
+    width = (CLAMP(width, MIN_WIDTH, MAX_WIDTH) / 8) * 8;
+    height = (CLAMP(height, MIN_HEIGHT, MAX_HEIGHT) / 16) * 16;
```

- **The screen and the terminal now get the same limited size**, at most 2560 by 1440 pixels. The terminal can no longer grow large enough to overflow.
- **A size of zero is ignored.** SPICE clients send zero for a disabled monitor. Before the fix, that crashed the console.
- **The minimum size is one character cell**, 8 by 16 pixels. Smaller sizes also crashed the console.

The fix does not change who can open a console. A user with `VM.Console` can still request one over SPICE.

## What We Reproduced

We compiled the unmodified `spiceterm.c` from five revisions of Proxmox's repository and called `spiceterm_resize()` directly with the sizes below, then printed the letter `A` repeatedly. We ran every size in a build with AddressSanitizer and UndefinedBehaviorSanitizer, which report memory errors. We also ran the advisory's size in a build with the `-O2` flags that Proxmox's Makefile uses. Everything ran in Debian 13 containers, on aarch64 and on emulated x86-64, with the same results on both.

This tests the flawed code, not a full attack. We did not run a Proxmox VE host, a SPICE server, or a SPICE client. That a client can deliver these sizes comes from the advisory and from Proxmox's commit message.

### The overflow

On the last commit before the fix, the advisory's size produced the numbers it describes. This is the sanitizer build's output, shortened. Lines starting with `[lab]` come from our test program:

```
spiceterm_resize: width=563714472 height=1024
...
src/spiceterm.c:1519:64: runtime error: signed integer overflow: 70464309 * 1280 cannot be represented in type 'int'
...
[lab]   terminal: width=70464309 height=64 total_height=1280
...
[lab]   heap block behind vt->cells: 18432 bytes = 2304.0 cells of 8 bytes
...
[lab]   screen: width=2560 height=1024
...
ERROR: AddressSanitizer: heap-buffer-overflow
READ of size 2
    #0 in spiceterm_show_cursor src/spiceterm.c:156
    #1 in spiceterm_puts src/spiceterm.c:1285
...
is located 0 bytes after 18432-byte region
```

The first bad access is a read just past the 2,304-cell buffer. When we let the program continue in a separate run, the next character was written outside the buffer.

Proxmox's commit message gives a second example, 524288 by 52432 pixels. It should need more than 4 billion cells but allocates 262,144. In our run, the first bad access was a 4-byte write past the end of the buffer.

### Without sanitizers, the overflow is silent

The `-O2` build printed no warning. It accepted more than 12,000 characters after the resize, most of them past the end of the buffer, before it crashed with a segmentation fault. The exact crash point depends on memory layout, so it will differ on a real host.

### The fix

We ran the same inputs against the fixed commit:

| Requested size (pixels)                                   | Before the fix                    | After the fix                     |
| --------------------------------------------------------- | --------------------------------- | --------------------------------- |
| 1024 × 768 (ordinary resize)                              | Works                             | Works                             |
| 563714472 × 1024                                          | Heap buffer overflow              | Limited to 2560 × 1024, no errors |
| 524288 × 52432                                            | Heap buffer overflow              | Limited to 2560 × 1440, no errors |
| 524288 × 26208, with the memory allocation forced to fail | Null pointer crash                | Limited to 2560 × 1440, no errors |
| 4 × 16                                                    | Assertion failure, process aborts | Raised to 8 × 16, no errors       |
| 0 × 0                                                     | Assertion failure, process aborts | Ignored, terminal keeps its size  |

### The 2013 change

We also ran the advisory's size against the 2013 revisions on either side of the "remove unneeded assertion" commit. The revision before it stopped at the assertion, `width <= MAX_WIDTH`, and never reached the overflow. The commit itself overflowed the buffer the same way the 2026 code does, and so did the first packaged version. The two early revisions needed small stand-ins for definitions that current headers no longer include. The stand-in keyboard code never ran in our tests.

## Who Is Exposed

The version alone does not decide exposure. A host is at risk when someone you would not trust with root on that host can open a console on it. Two cases stand out:

- **Hosting providers and shared clusters.** A customer who has the `PVEVMUser` role on their own container, root inside it, and access to port 3128 meets every requirement.
- **Proxmox VE 8.** [Support ended in August 2026](https://pve.proxmox.com/pve-docs/chapter-pve-faq.html). The newest packages in its `pve-no-subscription` repository on December 24 were `spiceterm` 3.3.1 and `vncterm` 1.8.2. Proxmox's advisory does not mention Proxmox VE 8. Treat it as affected.

If only trusted administrators can log in to Proxmox VE, nobody is in a position to use this flaw. Stolen credentials for a console-only account would change that.

The same two updates fix four more flaws. **CVE-2026-157866 also gives root on the host and is easier to reach**: according to the advisory, it needs only port 8006 and no login inside the container. It also works on virtual machines whose display is a serial terminal. A user with the `PVEVMAdmin` role on a single virtual machine can switch its display to one.

| CVE             | Component                           | Flaw                                                                    | CVSS 3.1 / 4.0 |
| --------------- | ----------------------------------- | ----------------------------------------------------------------------- | -------------- |
| CVE-2026-157312 | `spiceterm`                         | Integer overflow on resize (this post)                                  | 9.9 / 9.4      |
| CVE-2026-157866 | LibVNCServer, embedded in `vncterm` | Heap buffer overflow in the Tight encoder                               | 9.8 / 9.3      |
| CVE-2026-157310 | `vncterm`                           | Out-of-bounds write when handling escape sequences                      | 9.1 / 8.5      |
| CVE-2026-157311 | `spiceterm`                         | Out-of-bounds write when handling escape sequences                      | 9.1 / 8.5      |
| CVE-2026-157313 | `spiceterm`                         | Out-of-bounds read that leaks host process memory through the clipboard | 6.4 / 5.3      |

## Affected and Fixed Versions

We checked the `pve-no-subscription` package indexes on December 24, 2026. The `pve-enterprise` repository needs a subscription, so we could not check it.

| Product                               | Affected                                                                                           | Fixed                                                          |
| ------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| `spiceterm`                           | Before 3.4.3                                                                                       | 3.4.3                                                          |
| `vncterm`                             | Before 1.9.3                                                                                       | 1.9.3, including the fix for its embedded copy of LibVNCServer |
| Proxmox VE 9 (trixie)                 | `spiceterm` 3.4.0 to 3.4.2, `vncterm` 1.9.0 to 1.9.2                                               | `spiceterm` 3.4.3, `vncterm` 1.9.3                             |
| Proxmox VE 8 (bookworm)               | `spiceterm` 3.3.0 and 3.3.1, `vncterm` 1.8.0 to 1.8.2                                              | No fixed package found                                         |
| Proxmox VE 7 (bullseye)               | `spiceterm` 3.2-2, `vncterm` 1.7-1                                                                 | No fixed package found                                         |
| LibVNCServer, used outside Proxmox VE | Through 0.9.15, per the CVE record. The advisory confirms the flawed code in 0.9.9 through 0.9.15. | Fixed on the main branch. No fixed release as of December 24.  |

## What to Do Now

### 1\. Check the package versions on every node

```
dpkg-query -W spiceterm vncterm
```

You need `spiceterm` 3.4.3 and `vncterm` 1.9.3, or later.

### 2\. Upgrade

```
apt update
apt install --only-upgrade spiceterm vncterm
```

Updating these two packages does not require a reboot or stopping guests. Proxmox also fixed other serious flaws the same week, so plan a full `apt full-upgrade`. They include a QEMU guest-to-host escape (CVE-2026-137688), a PAM authentication flaw that might let an attacker log in as another user (PSA-2026-00141-1), and a command injection that lets users with the `PVESDNAdmin` role run commands as root on every node in the cluster (CVE-2026-158251, fixed in `libpve-network-api-perl` 1.6.16). Running virtual machines keep using the old QEMU until you stop and start them or migrate them to an updated node.

If anyone outside your admin team holds `PVESDNAdmin`, or another role with `SDN.Allocate`, also check `/etc/pve/sdn/subnets.cfg`. Each entry should start with `subnet: zone-address-prefix`, such as `subnet: zone1-10.0.0.0-24`. If an entry has shell characters such as `;` or `$` in that name, treat every node in the cluster as compromised.

On Proxmox VE 8, we found no fixed package to install. Apply steps 4 and 5, and move to Proxmox VE 9, because Proxmox VE 8 is no longer supported.

### 3\. Close consoles that were already open

A console that was open during the upgrade keeps running the old code until it is closed. List the running console processes:

```
ps -ef | grep -E '[s]piceterm|[v]ncterm'
```

Close any session that started before the upgrade, then run `dpkg-query` again to confirm the versions.

### 4\. Review who can open a console

```
pveum role list
pveum acl list
pveum user list
```

The first command shows which roles include `VM.Console` or `Sys.Console`, as `PVEVMUser` does. The other two show who holds those roles. Until a host is patched, keep those privileges with people you would trust with root on it.

### 5\. If you cannot upgrade today

Block port 3128 from untrusted networks and users. This cuts off the SPICE path used by CVE-2026-157312 and CVE-2026-157313. It also blocks SPICE access to virtual machines. It does not stop the other three flaws. CVE-2026-157866 and CVE-2026-157310 are reached through port 8006, and the advisory crashed `spiceterm` through its escape-sequence flaw, CVE-2026-157311, with no SPICE client connected. Restrict access to port 8006 and to console privileges too.

## How to Spot Exploitation Attempts

We found no published list of indicators of compromise for this flaw. The signs below come from the advisory, Proxmox's changelog, and our tests. We have not seen them on a compromised host.

**Very large resize requests.** `spiceterm` logs each resize to the console's task log. This command lists only requests above one billion pixels, far beyond any real window. Run it on each node:

```
grep -r 'spiceterm_resize:' /var/log/pve/tasks/ | awk -F'width=|height=' '$2 * $3 > 1000000000'
```

The advisory's successful run left this line:

```
spiceterm_resize: width=563714472 height=1024
```

A size slightly above 2560 by 1440 is not proof of an attack. Proxmox's changelog notes that ordinary large client windows also went past that limit before the fix. A 4K window is about 8.3 million pixels. By our calculation, width times height has to exceed about 27.5 billion for the buffer to come out too small. From about 13.7 billion, the size goes negative and the allocation fails, which crashes the console instead. After the upgrade, the log shows the size after it has been limited, so it no longer reveals what the client asked for.

[![Chart of requested window sizes before the fix. Up to about 13.7 billion pixels the buffer is large enough. Between about 13.7 and 27.5 billion the allocation fails and the console crashes. Above about 27.5 billion the buffer can be too small, which corrupts memory. A 4K window is 8.3 million pixels.](https://cdn.prod.website-files.com/673b71f0790aabf30bd30bc5/6b2ceed736a23c8c19277874_cve-2026-157312-03-resize-thresholds.png)](https://cdn.prod.website-files.com/673b71f0790aabf30bd30bc5/6b2ceed736a23c8c19277874_cve-2026-157312-03-resize-thresholds.png)\
How `spiceterm` handles a requested size before the fix. [View full size](https://cdn.prod.website-files.com/673b71f0790aabf30bd30bc5/6b2ceed736a23c8c19277874_cve-2026-157312-03-resize-thresholds.png).

**Crashed console processes.** On the researcher's test bench, about one exploit run in eight crashed the console. Check the system log:

```
journalctl --no-pager | grep -E '(spiceterm|vncterm).*(segfault|general protection|got signal)'
```

**Do not rely on the task status.** The successful run in the advisory ended with `TASK OK`. The advisory also notes that a `spiceterm` crash can leave the task marked as OK, with the crash visible only in the system log.

**Do not rely on package verification.** The attack works in memory. On the researcher's hosts, `dpkg -V spiceterm` reported no changes afterwards.

**A clean log does not rule out an attack.** Someone who gained root on the host could have edited or deleted these logs.

If you find signs of code execution, treat the node and every guest on it as compromised. Isolate the node, preserve its logs, and rotate credentials for the cluster, its backups, and the systems it hosts.

## How StepSecurity Helps

Start with the Proxmox updates above. StepSecurity does not patch Proxmox VE, and we have not tested our products against this attack. Dev Machine Guard helps with a related risk: vulnerable copies of LibVNCServer on developer machines.

### Find LibVNCServer on developer machines

CVE-2026-157866 is a flaw in LibVNCServer itself, and Proxmox's update fixes only the copy inside `vncterm`. Developers can have the same library installed through Homebrew or a Linux package manager. On December 24, Homebrew's current version was 0.9.15, and Debian listed its bookworm, trixie, and sid packages as vulnerable.

[StepSecurity Dev Machine Guard](https://www.stepsecurity.io/dev-machine-guard) inventories the OS packages on each developer machine it runs on:

1. Open [System Packages](https://docs.stepsecurity.io/developer-machines/packages/system-packages) and select the **macOS** or **Linux** tab.
2. Search for `libvncserver`. On Debian and Ubuntu, the package is called `libvncserver1`.
3. Open the package to see each installed version and the devices that have it.

Having the library installed does not expose a machine by itself. It is at risk when a program that uses LibVNCServer is running a VNC server that an attacker can connect to. Linux distributions often backport fixes, so compare the full package version with your distribution's advisory. Copies built into another program, as in `vncterm`, do not appear as a separate package.

When fixed packages arrive, open the same page to confirm that they reached every machine. Dev Machine Guard scans every 4 hours by default, and a **temporary boost** in **Settings** scans more often during a rollout.

[Start Free with StepSecurity](https://www.stepsecurity.io/start-free) to see what your developer machines are running.

## References

- [John Jean: Proxmox VE <= 9.3, hypervisor takeover from a container or VM console](https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/)
- [Proxmox PSA-2026-00144-1: spiceterm and vncterm code execution vulnerabilities](https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/page-7#post-878896)
- [spiceterm fix commit 1a4035c](https://git.proxmox.com/?p=spiceterm.git;a=commit;h=1a4035ceb72160e2fe305219873e62e66bad511f), "resize: clamp the requested terminal size"
- [spiceterm 3.4.3 changelog](https://git.proxmox.com/?p=spiceterm.git;a=commit;h=e67ba3d9c8dd4e178f3c372665f53440c0c9eb0c)
- [spiceterm commit ead260d](https://git.proxmox.com/?p=spiceterm.git;a=commit;h=ead260d74d2348610d190cba685fa66e95db2f7c), "remove unneeded assertion" (October 8, 2013)
- [NVD: CVE-2026-157312](https://nvd.nist.gov/vuln/detail/CVE-2026-157312)
- [NVD: CVE-2026-157866](https://nvd.nist.gov/vuln/detail/CVE-2026-157866)
- [NVD: CVE-2026-157310](https://nvd.nist.gov/vuln/detail/CVE-2026-157310)
- [NVD: CVE-2026-157311](https://nvd.nist.gov/vuln/detail/CVE-2026-157311)
- [NVD: CVE-2026-157313](https://nvd.nist.gov/vuln/detail/CVE-2026-157313)
- [LibVNCServer advisory GHSA-h6cx-vwvv-2xf4](https://github.com/LibVNC/libvncserver/security/advisories/GHSA-h6cx-vwvv-2xf4)
- [Debian security tracker: CVE-2026-157866](https://security-tracker.debian.org/tracker/CVE-2026-157866)
- [Proxmox VE Administration Guide: User Management](https://pve.proxmox.com/pve-docs/chapter-pveum.html)
- [Ostorlab: Proxmox VE Console Escape to Host Root](https://blog.ostorlab.co/proxmox-ve-console-escape-host-root-cve-2026-157312.html)
- [Rescana: Proxmox VE Console Flaws Enable Root Hypervisor Takeover](https://www.rescana.com/post/proxmox-ve-spiceterm-vncterm-cve-2026-157312-hypervisor-takeover-upgrade-now)
- [Ventura Systems: Proxmox VE, from a console permission to root on the hypervisor](https://venturasystems.tech/blog/proxmox-psa-2026-00144-1-spiceterm-vncterm-consoles)
- [NVD: CVE-2026-158251](https://nvd.nist.gov/vuln/detail/CVE-2026-158251)
- [StepSecurity documentation: System Packages](https://docs.stepsecurity.io/developer-machines/packages/system-packages)
- [CISA Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

*All testing ran in containers on a machine we own.*
