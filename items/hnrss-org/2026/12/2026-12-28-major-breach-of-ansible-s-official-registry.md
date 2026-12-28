---
title: Major breach of Ansible's official registry
link: https://lava.security/blog/ansible-galaxy-compromise
source: hnrss-org
published: 2026-12-28T17:00:54Z
updated: 2026-12-28T17:00:54Z
first_seen: 2026-12-28T19:57:41.874853745Z
authors:
- geerlingguy
content: extracted
html: 2026-12-28-major-breach-of-ansible-s-official-registry.html
remote_preview:
  url: https://www.datocms-assets.com/235501/1798470377-lava-blog-brand_gemini-3-nano-banana-pro-2026-12-28_15-06-06.png?w=1200&h=630&fit=crop&auto=format
---

[![](https://lava.security/images/icons/arrow-right-dark.svg)Blog](https://lava.security/blog)

## Lava Research Team Uncovers Major Breach of Ansible’s Official Registry

Lava uncovered the exploitation of a critical zero-day vulnerability in Ansible’s official registry, putting organizations worldwide at risk of a software supply chain attack through malicious updates to trusted collections.

![](https://www.datocms-assets.com/235501/1798470377-lava-blog-brand_gemini-3-nano-banana-pro-2026-12-28_15-06-06.png?w=1600&h=836&fit=crop&auto=format)

## Key Facts

- On December 26, 2026, Lava discovered that an attacker had exploited a zero-day vulnerability to compromise Ansible Galaxy’s production infrastructure.

- The compromise raises the risk of malicious updates being distributed through trusted collections across the registry.

- Lava reported the compromise to Red Hat the same day. Galaxy has been offline since.

- Red Hat acknowledged our report. On December 28, the Ansible Community team [publicly confirmed](https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041) a security incident affecting Galaxy and said the site will remain offline during the investigation.

- The speed of the attacker’s activity raises the possibility that AI tools were used in the attack.

Organizations that downloaded collections from Ansible Galaxy since December 7, when the attack took place, directly or through a mirror or cache, should verify their integrity using the recommendations below.

While Galaxy remains offline, you can use [Ansible Check](https://lava.security/ansible-check), our free tool, to scan collections and roles directly from GitHub for risky code, misconfigurations and exposed secrets. This does not replace the integrity checks.

**We are withholding technical details of the vulnerability while coordinating disclosure with Red Hat. This article will be updated as additional information becomes available.**

## What Are Ansible and Ansible Galaxy?

Ansible is an open-source automation tool widely used to manage IT infrastructure at scale. Teams use it to configure servers, manage networking equipment, deploy applications and automate infrastructure across on-premises and cloud environments.

Ansible Galaxy is the public registry where developers share automation code as collections and roles.

With thousands of collections and hundreds of millions of downloads, Ansible Galaxy plays a critical role in automating data center and cloud infrastructure worldwide, from bare-metal servers and network fabrics to GPU clusters and cloud storage.

Teams use Galaxy collections and roles to automate tasks across these environments:

- **Server infrastructure** (bare-metal provisioning, operating systems, firmware and out-of-band management)

- **Networking** (switches, routers, firewalls and network configuration)

- **Storage** (storage arrays, distributed file systems and storage networks)

- **AI infrastructure** (GPU servers, drivers and cluster configuration)

- **Virtualization and orchestration** (hypervisors, virtual machines and Kubernetes)

- **Cloud infrastructure** (compute, networking, storage and identity management)

For example, a single Ansible playbook can configure a server’s management interface, assign its switch ports to a VLAN and mount shared storage.

## Why This Matters

Infrastructure automation operates with some of the highest privileges in an organization.

A single automation workflow can make changes across thousands of servers, network devices and storage systems. A compromised collection running within that workflow could inherit those same privileges.

Even organizations that pin their collection versions should review their exposure. Version pinning alone cannot guarantee that the code downloaded from a compromised registry matches the release originally reviewed and approved.

## What Organizations Should Do Now

As a precaution, we recommend that organizations review their use of Ansible Galaxy, particularly in automated deployment pipelines and infrastructure management environments.

Identify collections downloaded from Ansible Galaxy since December 7, 2026, including those retrieved automatically by CI/CD pipelines, internal artifact repositories and third-party mirrors or proxies.

Preserve relevant build logs, downloaded archives and cached artifacts to support further investigation.

### Verify the integrity of downloaded collections

Use the files saved with the original build, because a fresh download only shows what Galaxy serves today.

- If you saved the archive, compare its SHA-256 checksum with the one you recorded when you approved the release.

- If you kept only the installed files, compare them with a trusted copy from an approved build.

- If the collection is signed, verify its manifest with a signing key you trust.

If something differs, investigate before running it again. A different checksum does not always mean tampering, because repackaging the same files can change it as well, but treat it as suspicious until you can explain the difference. If you cannot explain it, treat the systems where the collection ran as potentially compromised and rotate the credentials your automation could access.

## Responsible Disclosure

Lava reported its findings to Red Hat Product Security on December 26, 2026. Red Hat acknowledged the report and confirmed that it is actively investigating the incident.

Given the evidence of exploitation and the potential impact on downstream organizations, we are publishing this brief report in coordination with Red Hat to provide users with actionable guidance while the investigation continues.

We remain committed to coordinated disclosure and will publish our full technical research once it is appropriate to do so.

**This article will be updated with additional findings, remediation information and the full technical analysis.**
