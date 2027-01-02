---
title: Vim flaw allows Linux, macOS command execution when opening files
link: https://github.com/vim/vim/security/advisories/GHSA-f7c2-f595-5frh
source: hnrss-org
published: 2026-12-28T19:09:21Z
updated: 2026-12-28T19:09:21Z
first_seen: 2027-01-02T01:31:48.382480022Z
authors:
- wondersky
summary: 'https://www.bleepingcomputer.com/news/security/vim-flaw-lets... Comments URL: https://news.ycombinator.com/item?id=51092557 Points: 100 # Comments: 24'
content: extracted
html: 2026-12-28-vim-flaw-allows-linux-macos-command-execution-when-opening.html
remote_preview:
  url: https://opengraph.githubassets.com/3efb154bb709c7abd69877e933fbe4a9699cecaafcaeddef08724adc633a5005/vim/vim/security/advisories/GHSA-f7c2-f595-5frh
  alt: 'Arbitrary Command Execution via Key Codes Set from a Modeline in Vim < 9.2.1608 ====================================================== Date: 27.12.2026 Severity: High CVE: CVE-2026-160591 CWE:...'
---

Date: 27.12.2026\
 Severity: High\
 CVE: CVE-2026-160591\
 CWE: Improper Neutralization of Special Elements used in an OS Command\
 ('OS Command Injection') (CWE-78)

## Summary

A modeline can set terminal key codes, such as `set <F9>=...` or\
 `set <Char-nr>=...`, even when 'modelinestrict' is on. This turns the\
 responses that the terminal sends by itself, for example the answer to the\
 cursor position request, into key presses, which can execute commands from\
 the opened file without any key press by the user.

## Description

When an option is set, `validate_opt_idx()` in `src/option.c` enforces the\
 restrictions for modelines and the sandbox. For a key code (`t_xx` or a\
 `<key>` name) the option index is negative and the key code carries none of\
 the option flags, so both the modeline check and the sandbox check are\
 skipped:

- in a modeline, the check only rejects options with the `P_SECURE` or\
   `P_NO_ML` flag, and only consults the 'modelinestrict' whitelist for a\
   non-negative option index, so a key code is always accepted;
- in the sandbox, the check only rejects options with the `P_SECURE` flag,\
   so a key code is accepted there as well.

This also contradicts `:help :set-termcap`, which states that the `t_xx`\
 options cannot be set from a modeline or in the sandbox.

By mapping the bytes of a terminal response to characters, for example the\
 `<Esc>[2` of the cursor position report requested at startup, a modeline in\
 an ordinary text file can synthesize a command such as `Y@"` that yanks a\
 line and executes it, so opening the file runs a command of the author's\
 choosing. The same applies to focus reporting responses in a running Vim,\
 and, through the sandbox gap, to the commands in a tags file even with\
 'nomodeline'.

The issue has been addressed by rejecting any attempt to set a key code\
 from a modeline and in the sandbox.

## Impact

A person who opens a text file from an untrusted source, with any name such\
 as README.md or Makefile, runs operating-system commands chosen by its\
 author with their own privileges. Exploitation requires:

- Vim running on a Unix-like system in a terminal that answers the cursor\
   position request,
- 'modeline' enabled, which is the default for a non-root user
- the victim opening the file

It works in the default configuration for terminal Vim, the GUI version is not affected.

## Acknowledgements

The Vim project would like to thank raster0x2a for reporting the issue.

## References

The issue has been fixed as of Vim patch [v9.2.1608](https://github.com/vim/vim/releases/tag/v9.2.1608).

- [Commit](https://github.com/vim/vim/commit/d94aed75ce6b32b93d5f76e8a748ae1fd93ef268)
- [Github Security Advisory](https://github.com/vim/vim/security/advisories/GHSA-f7c2-f595-5frh)
