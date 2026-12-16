---
title: Decoupling the Unix Dynamic Linker from the C Library
link: https://arxiv.org/abs/2612.23815
source: hnrss-org
published: 2026-12-16T14:01:47Z
updated: 2026-12-16T14:01:47Z
first_seen: 2026-12-16T18:51:15.470109892Z
authors:
- mfrw
content: extracted
html: 2026-12-16-decoupling-the-unix-dynamic-linker-from-the-c-library.html
remote_preview:
  url: https://arxiv.org/static/browse/0.3.4/images/arxiv-logo-fb.png
  alt: arXiv logo
---

[View PDF](https://arxiv.org/pdf/2612.23815) [HTML (experimental)](https://arxiv.org/html/2612.23815v1)

> Abstract:The loader, or dynamic linker, builds a process's memory image before the program runs. Its work includes mapping shared libraries into memory, resolving symbols and applying relocations. On Unix-like systems, the loader is tightly coupled with the C library. A program that uses a loader of its own must therefore also bring its own libc in place of the system's, which is too great a maintenance burden for most developers. This holds back innovation in the loader. \
> This paper shows that the loader and libc can be separated. We define a small public interface between them. In it, the loader owns loading, linking and thread-local storage, and libc owns everything else. We reorganize glibc, musl and FreeBSD's libc around the interface without changing their ABIs and validate them with their own test suites. To demonstrate what the separation enables, we write a loader from scratch that works with all three C libraries. We add three features to it, such as performing a whole-program analysis at load time to strengthen control-flow protection. Each needs only a small change to the loader and none to libc. With this separation, loader ideas that required changing libc for everyone can now be explored by anyone in their own programs.

|           |                                                                                                                                               |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Comments: | 14 pages                                                                                                                                      |
| Subjects: | Operating Systems (cs.OS); Software Engineering (cs.SE)                                                                                       |
| Cite as:  | [arXiv:2612.23815](https://arxiv.org/abs/2612.23815) \[cs.OS\]                                                                               |
|           | (or [arXiv:2612.23815v1](https://arxiv.org/abs/2612.23815v1) \[cs.OS\] for this version)                                                     |
|           | [https://doi.org/10.48550/arXiv.2612.23815](https://doi.org/10.48550/arXiv.2612.23815)  arXiv-issued DOI via DataCite (pending registration) |

## Submission history

From: Rui Ueyama \[[view email](https://arxiv.org/show-email/31c083e6/2612.23815)\] \
 **\[v1\]** Tue, 15 Dec 2026 06:05:52 UTC (32 KB)
