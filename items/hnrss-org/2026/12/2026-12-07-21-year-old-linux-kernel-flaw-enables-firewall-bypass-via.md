---
title: 21-year-old Linux kernel flaw enables firewall bypass via crafted IPv6 packets
link: https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/
source: hnrss-org
published: 2026-12-07T21:20:41Z
updated: 2026-12-07T21:20:41Z
first_seen: 2026-12-08T07:33:43.175335559Z
authors:
- talboren
content: extracted
html: 2026-12-07-21-year-old-linux-kernel-flaw-enables-firewall-bypass-via.html
remote_preview:
  url: https://orca.security/wp-content/uploads/2026/05/orca-blog-rapid-response-linux-kernel-etc-shadow.jpg?resize=808,480
---

A critical vulnerability (CVE-2026-139281, CVSS 9.1) was disclosed affecting the Linux kernel’s IPv6 connection tracking subsystem, allowing attackers to bypass stateful firewall rules and reach services that should be blocked. Due to the potential for unauthorized access to internal services, immediate patching is recommended.

## CVE-2026-139281 at a glance

- **Affected component:** Linux kernel IPv6 connection tracking (Netfilter `nf_conntrack_reasm.c`)
- **Severity:** Critical, CVSS 9.1
- **Authentication required:** None
- **Impact:** Bypass of stateful iptables or nftables firewall rules to reach blocked services
- **Affected versions:** Kernel 2.6.15 through 7.3.x with IPv6 conntrack enabled, present for 21 years
- **Exploitation status:** No public proof-of-concept and no in-the-wild exploitation reported at the time of writing
- **Fix:** Upgrade to 5.10.275, 5.15.226, 6.1.193, 6.6.163, 6.12.119, 6.18.65, 7.3.6, or mainline 7.4-rc1

## What is CVE-2026-139281?

The issue originates from the IPv6 fragment reassembly code in Netfilter’s connection tracking module (`nf_conntrack_reasm.c`), where the `find_prev_fhdr()` function stores a Next Header byte offset in a `u8` variable. When a chain of IPv6 extension headers pushes the offset past 255 bytes, the value wraps to zero.

The vulnerability was introduced in kernel 2.6.15 in January 2006 and has been present for 21 years. It was discovered by security researchers at France’s ANSSI (National Agency for Information Systems Security).

## How do attackers exploit the IPv6 firewall bypass?

The wrapped offset causes conntrack to record a different transport-layer tuple than what the kernel actually delivers. For example, conntrack may log a packet as UDP port 53 (DNS) while it is delivered to UDP port 9999, allowing blocked traffic through stateful iptables or nftables rules.

No authentication is required to exploit this issue, and the attack is deterministic with no race condition; the attacker controls the header chain layout and therefore the wrapped offset.

## Which Linux kernel versions are affected?

The following components are affected: the Linux kernel’s `nf_conntrack_reasm.c` module, in all versions from 2.6.15 through 7.3.x where IPv6 conntrack is enabled (`nf_defrag_ipv6` module loaded). This module is loaded automatically when IPv6 connection tracking or filtering is configured. Virtually all Linux servers, VMs, and containers using IPv6 with stateful firewall rules are potentially impacted.

### Which Linux distributions are affected?

- **RHEL 8:** Fixed via RHSA-2026:107608; RHEL 9, RHEL 10, and OpenShift RHCOS fixes are pending.
- **Debian:** Bookworm (12) and Trixie (13) are vulnerable; Sid and Forky carry the fix (7.3.6-1).
- **Ubuntu:** All supported kernel packages are listed as vulnerable, with fixes pending evaluation.
- **AlmaLinux:** Fixed via ALSA-2026:107608.

## Why is CVE-2026-139281 high risk?

At the time of writing, no proof-of-concept exploit has been publicly released, and no in-the-wild exploitation has been reported. Regardless, the severity and ease of exploitation make this vulnerability high risk, especially in internet-facing deployments.

Successful exploitation could allow attackers to bypass firewall rules to access restricted services, reach internal network endpoints that should be isolated, and potentially pivot through exposed services, leading to data exposure or further infrastructure compromise.

## How to patch and mitigate CVE-2026-139281

Users should upgrade to the following patched kernel versions:

- 5.10.275
- 5.15.226
- 6.1.193
- 6.6.163
- 6.12.119
- 6.18.65
- 7.3.6
- Mainline 7.4-rc1

As a workaround, administrators can disable IPv6 on systems that do not require it, or drop IPv6 fragments at the network border to eliminate the attack path.

## How Orca helps you find and prioritize vulnerable Linux kernel assets

Orca enables customers to quickly identify assets running vulnerable kernel versions, understand their exposure in context, including internet accessibility, runtime reachability, and asset criticality, and prioritize remediation based on real risk rather than CVSS alone. Orca’s platform highlights affected assets directly in the alert view, helping security teams focus on the most critical remediation paths first.
