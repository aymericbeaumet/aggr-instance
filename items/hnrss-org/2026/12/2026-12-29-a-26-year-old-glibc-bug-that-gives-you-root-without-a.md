---
title: A 26-year-old glibc bug that gives you root without a password
link: https://wakefield.co/research/glibc-local-privilege-escalation
source: hnrss-org
published: 2026-12-29T20:01:30Z
updated: 2026-12-29T20:01:30Z
first_seen: 2026-12-30T00:23:04.377191034Z
authors:
- MrFinch
content: extracted
html: 2026-12-29-a-26-year-old-glibc-bug-that-gives-you-root-without-a.html
remote_preview:
  url: https://wakefield.co/og/research-glibc-lpe.png
  alt: The title, A 26-year-old glibc bug gives you root without a password, next to a terminal full of leaked bytes.
---

We reproduced the bug on Debian, Ubuntu, RHEL, Fedora, Amazon Linux and Arch and helped glibc fix it. Most systems are still vulnerable.

[Are you affected? ↓](https://wakefield.co/research/glibc-local-privilege-escalation#who_is_affected)

[Yigit Colakoglu](https://x.com/arg3t), [Toon Kling](https://github.com/ToonKling), [Ozgun Kultekin](https://x.com/kultekin), and [Taha Biyikli](https://x.com/tahabiyikli) at Wakefield

## Nov 2026 What counts as language

In Linux, the `LANGUAGE` env variable controls the language programs respond with while `OUTPUT_CHARSET` selects the encoding used when printing. When testing glibc recently, Wakefield agents set `LANGUAGE=de` and `OUTPUT_CHARSET=UTF-7` on Debian 12, and ran `su` with invalid arguments.

```
$ OUTPUT_CHARSET='UTF-7//...02656.02657...' LANGUAGE=de su -Z
+ACU-s: Ung+APw-ltige Option -- +ACU-c
+AA56.02657.02658.02659...
```

The pattern in line 2 came from the marker in `OUTPUT_CHARSET`. It should not have appeared in the error message.

Digging into the code, we noticed that an encoding issue inside **glibc** led to attacker-controlled input being used as the second parameter in `fprintf`. There was a format string vulnerability in glibc itself!

With this, it took our agents a couple of cents to write an exploit that dropped a root shell on Debian, Ubuntu, RHEL, Fedora, Amazon Linux and Arch.

## 1999 → 2000 Environment variable handling in glibc

`OUTPUT_CHARSET` arrived in glibc in August 1999.

[glibc · c90a2db6 · Aug 22 1999![commit c90a2db6, Ulrich Drepper, 22 Aug 1999. Subject: Update. ChangeLog: intl/dcgettext.c (_nl_find_msg): Rewrite to use gconv instead of iconv for glibc.](https://wakefield.co/research/glibc-lpe/r00.webp)](https://sourceware.org/git/?p=glibc.git;a=commit;h=c90a2db6e0c4)

[Full diff](https://sourceware.org/git/?p=glibc.git;a=commitdiff;h=c90a2db6e0c4) · [Raw patch](https://sourceware.org/git/?p=glibc.git;a=commitdiff_plain;h=c90a2db6e0c4)

Ulrich Drepper was switching `gettext`, the part of glibc that looks up translations, over to glibc’s own character converter, `gconv`. Halfway through `intl/loadmsgcat.c` there’s a comment explaining what to do if the machine’s locale is set up wrong.

[glibc · intl/loadmsgcat.c @ c90a2db6![The output charset should normally be determined by the locale. But sometimes the locale is not used or not correctly set up so we provide a possibility to override this. outcharset = getenv (\"OUTPUT_CHARSET\");](https://wakefield.co/research/glibc-lpe/r01.webp)](https://sourceware.org/git/?p=glibc.git;a=blob;f=intl/loadmsgcat.c;hb=c90a2db6e0c4661091a9c5b1454a9beffc611e9e#l255)

[Commit](https://sourceware.org/git/?p=glibc.git;a=commit;h=c90a2db6e0c4661091a9c5b1454a9beffc611e9e) · [Full diff](https://sourceware.org/git/?p=glibc.git;a=commitdiff;h=c90a2db6e0c4661091a9c5b1454a9beffc611e9e) · [Raw patch](https://sourceware.org/git/?p=glibc.git;a=commitdiff_plain;h=c90a2db6e0c4661091a9c5b1454a9beffc611e9e)

glibc's `gettext` looks up the message, then converts the translation to the character set your terminal uses. `OUTPUT_CHARSET` overrides that last step.

Drepper had added a check for `LANGUAGE` a year earlier, but there’s no equivalent here. Even in a setuid program, glibc just called `getenv()`. This is the commit the glibc team points to in the [advisory](https://www.openwall.com/lists/oss-security/2026/12/08/8).

That omission let us choose the encoding of a root process’s error messages.

There was a second chance to catch it. On September 26, 2000, glibc got a list of environment variables to remove before starting a setuid program.

[glibc · sysdeps/generic/unsecvars.h @ 74955460 · Sep 26 2000![Environment variable to be removed for SUID programs: GCONV_PATH, LOCALDOMAIN, LOCPATH, MALLOC_TRACE, NLSPATH, RESOLV_HOST_CONF RES_OPTIONS, TMPDIR, TZDIR](https://wakefield.co/research/glibc-lpe/r02.webp)](https://sourceware.org/git/?p=glibc.git;a=blob;f=sysdeps/generic/unsecvars.h;hb=74955460c5#l8)

[Commit](https://sourceware.org/git/?p=glibc.git;a=commit;h=74955460c5) · [Full diff](https://sourceware.org/git/?p=glibc.git;a=commitdiff;h=74955460c5) · [Raw patch](https://sourceware.org/git/?p=glibc.git;a=commitdiff_plain;h=74955460c5)

`OUTPUT_CHARSET` wasn’t on the list either. It had been around for over a year when glibc 2.2 shipped on November 9, 2000, with the new UTF-7 converter.

In glibc 2.44, the same list has 34 names, each now ending in `\0` instead of being separated by commas.

[glibc · sysdeps/generic/unsecvars.h @ glibc-2.44![the 34-entry UNSECURE_ENVVARS list in glibc 2.44, from GCONV_PATH to TZDIR, without OUTPUT_CHARSET](https://wakefield.co/research/glibc-lpe/r03.webp)](https://sourceware.org/git/?p=glibc.git;a=blob;f=sysdeps/generic/unsecvars.h;hb=refs/tags/glibc-2.44#l7)

Still no `OUTPUT_CHARSET`.

## Sep 2000 UTF-7 and null termination

UTF-7 was a workaround for mail systems that could only handle 7-bit ASCII. Bruno Haible added it to glibc in September 2000. Here’s his list of characters that get through unchanged.

[glibc · iconvdata/utf-7.c @ f6ad4726 · Sep 2000![The set of direct characters: A-Z a-z 0-9 ' ( ) , - . / : ? space tab lf cr](https://wakefield.co/research/glibc-lpe/r04.webp)](https://sourceware.org/git/?p=glibc.git;a=blob;f=iconvdata/utf-7.c;hb=f6ad47269a#l43)

[Commit](https://sourceware.org/git/?p=glibc.git;a=commit;h=f6ad47269a) · [Full diff](https://sourceware.org/git/?p=glibc.git;a=commitdiff;h=f6ad47269a) · [Raw patch](https://sourceware.org/git/?p=glibc.git;a=commitdiff_plain;h=f6ad47269a)

Most other characters are written in Base64. Here’s the same `su` error in English and German on Debian 12. For comparison, we also converted “Ungültige Option” to UTF-7 with `iconv`.

Debian 12 Message encoding

*01* Start with an invalid option

```
$ /usr/bin/su -Z
/usr/bin/su: invalid option -- 'Z'
Try 'su --help' for more information.
```

*02* Switch to German

```
$ LANGUAGE=de /usr/bin/su -Z
/usr/bin/su: Ungültige Option -- Z
Try 'su --help' for more information.
```

*03* Convert just the phrase to UTF-7

```
$ echo 'Ungültige Option' | iconv -f UTF-8 -t UTF-7
Ung+APw-ltige Option
```

What su printed in our UTF-7 test

```
+ACU-s: Ung+APw-ltige Option -- +ACU-c
+AA56.02657.02658.02659...
```

The `+APw-` is just how UTF-7 writes `ü`.

Now look at the second line. The message should have ended before it. Instead there’s a `+AA`, followed by a run of numbers. That’s the marker from `OUTPUT_CHARSET`, and `su` is printing it back to us.

The `+AA` is what’s left of the null terminator. `gettext` converts it along with the rest of the message. glibc’s UTF-7 converter doesn’t pass a null byte through, so it writes it in Base64, just as it did with `ü`. Base64 turns every six bits into one letter, and six zero bits make an `A`. The null character is 16 zero bits: two `A`s, with four bits left over.

That leaves three printable characters where the message should end. `printf` doesn’t stop at them. It prints `+AA`, then keeps going into the next bytes in memory, which hold the marker.

On its own, this is an out-of-bounds read: `su` prints whatever happens to follow the message in memory.

## 2020 Changes introduced in 2020

That left the question of why the marker was sitting right after the message. And if all the code so far had shipped by 2000, why did the same test fail on CentOS 7 and Amazon Linux 2, which are far newer than that?

The answer to both turned out to be in two commits from 2020. The first, from July, fixed an old `iconv` bug. In it, Arjun Shankar rewrote the parser for character set names. The new parser made a temporary copy of the name on the heap.

[glibc · 91927b7c · Jul 2020 · glibc 2.32![Rewrite iconv option parsing [BZ #19519]](https://wakefield.co/research/glibc-lpe/r05.webp)](https://sourceware.org/git/?p=glibc.git;a=commit;h=91927b7c76)

[Full diff](https://sourceware.org/git/?p=glibc.git;a=commitdiff;h=91927b7c76) · [Raw patch](https://sourceware.org/git/?p=glibc.git;a=commitdiff_plain;h=91927b7c76)

Two months later, a separate fix taught `gettext` to use that parser for `OUTPUT_CHARSET`. People wanted options like `UTF-8//TRANSLIT` to work.

[glibc · 7d4ec75e · Sep 2020 · glibc 2.33![intl: Handle translation output codesets with suffixes [BZ #26383]](https://wakefield.co/research/glibc-lpe/r06.webp)](https://sourceware.org/git/?p=glibc.git;a=commit;h=7d4ec75e11)

[Full diff](https://sourceware.org/git/?p=glibc.git;a=commitdiff;h=7d4ec75e11) · [Raw patch](https://sourceware.org/git/?p=glibc.git;a=commitdiff_plain;h=7d4ec75e11)

Neither bug report was about translations running past the end of a buffer. But in our tests the translated message sometimes ended up in memory the parser had just used. That’s why the marker, which was part of the character set name, turned up in an error about an invalid option.

## Nov 2026 Local privilege escalation

The marker showed that the error message extended past the end of the translation into bytes we controlled. That mattered because `getopt` passed the translated string as the second argument to `fprintf`: the format string.

Iván Arce described a related bug on Bugtraq in September 2000. In his report, users could supply the translation catalog themselves. By the time the report appeared, glibc had already tightened catalog loading through `catopen`.

[Bugtraq · CORE-090400 · Sep 4 2000![By building and installing a custom messages database an attacker can control the output of the message retrieval functions that get feed to the printf(3) functions ... execute arbitrary code as a privileged user (root) using almost any SUID program](https://wakefield.co/research/glibc-lpe/r07.webp)](https://lwn.net/2000/0907/a/locale.php3)

Our translation came straight from Debian’s package. The conversion left it unterminated, and `fprintf` read past its end. About two hours into the investigation, we had a root shell on Debian 12, before `su` ever asked for a password.

That left us with a broader question: how much of this depended on Debian? Our agents [tested the same bug across several distributions](https://wakefield.co/research/glibc-local-privilege-escalation#who_is_affected).

## Dec 8, 2026 Patching glibc

We sent our report to the glibc security team on November 11, along with a patch for every supported glibc branch.

There were several places the bug could have been fixed. We chose the earliest one: a setuid program should never have accepted `OUTPUT_CHARSET` from the user in the first place. That also meant leaving the UTF-7 converter alone.

The patch makes two changes. First, it adds `OUTPUT_CHARSET` to the list of variables the loader removes before a setuid program starts. This is the list from September 2000.

**01** **At startup** sysdeps/generic/unsecvars.h

```
  "NIS_PATH\0"
  "NLSPATH\0"
+ "OUTPUT_CHARSET\0"
  "RESOLV_HOST_CONF\0"
  "RES_OPTIONS\0"
```

**Added to the list** The program starts without the override.

That only covers the environment at startup. A program can set the variable again while it runs, so the second change makes `gettext` ignore `OUTPUT_CHARSET` whenever the program is in secure mode.

**02** **At lookup** intl/dcigettext.c

```
- getenv ("OUTPUT_CHARSET")
+ __libc_secure_getenv ("OUTPUT_CHARSET")
```

**Ordinary execution** Value if set \
**Secure execution** NULL

Our German error message still reads “Ungültige Option”.

After reviewing the patch, the glibc team worked with the distributions to release it on December 8.

You can [read the full patch on GitHub](https://github.com/bminor/glibc/commit/360590d3b2339f1418e82806c334a3dffc7313e7). The original commit is below.

[glibc · 360590d3 · Dec 8 2026![diff: getenv (\"OUTPUT_CHARSET\") becomes __libc_secure_getenv (\"OUTPUT_CHARSET\"), and OUTPUT_CHARSET is added to unsecvars.h](https://wakefield.co/research/glibc-lpe/r08.webp)](https://sourceware.org/git/?p=glibc.git;a=commitdiff;h=360590d3b2)

[Commit](https://sourceware.org/git/?p=glibc.git;a=commit;h=360590d3b2) · [Raw patch](https://sourceware.org/git/?p=glibc.git;a=commitdiff_plain;h=360590d3b2)

## 1998 → 2026 Prior research

On May 19, 1998, Drepper checked in a patch that changed how `gettext` handled `LANGUAGE`.

[glibc · ChangeLog · May 19, 1998](https://sourceware.org/git/?p=glibc.git;a=commit;h=3081378bb2)

```
* intl/dcgettext.c: In SUID binaries don't let language part of
  locale value contain path elements.
```

[glibc · ChangeLog · May 19, 1998![Ulrich Drepper’s commit and the May 19 ChangeLog entry](https://wakefield.co/research/glibc-lpe/r09.webp)](https://sourceware.org/git/?p=glibc.git;a=commit;h=3081378bb2)

You could give `gettext` a list of languages in order of preference. If a setuid program came across a language name with a slash in it, it would now skip that entry and try the next one.

[intl/dcgettext.c · 3081378bb2 · May 19, 1998](https://sourceware.org/git/?p=glibc.git;a=blob;f=intl/dcgettext.c;h=777dd31d04ae8636d841f7ea45fb6e1567917f46;hb=3081378bb2#l368) · [Commit](https://sourceware.org/git/?p=glibc.git;a=commit;h=3081378bb2) · [Full diff · 28 files](https://sourceware.org/git/?p=glibc.git;a=commitdiff;h=3081378bb2) · [Raw patch](https://sourceware.org/git/?p=glibc.git;a=commitdiff_plain;h=3081378bb2)

```
@@ -343,6 +364,15 @@ DCGETTEXT (domainname, msgid, category)
      while (categoryvalue[0] != '\0' && categoryvalue[0] != ':')
        *cp++ = *categoryvalue++;
      *cp = '\0';
+
+     /* When this is a SUID binary we must not allow accessing files
+        outside the dedicated directories.  */
+     if (ENABLE_SECURE
+         && (memchr (single_locale, '/',
+             _nl_find_language (single_locale) - single_locale)
+         != NULL))
+       /* Ingore this entry.  */
+       continue;
    }
 
       /* If the current locale value is C (or POSIX) we don't load a
```

We also checked older glibc patches and security reports to see if anyone else had noticed the problem. In 2022, glibc added the IMAP variant of UTF-7. It had the same problem with the end of the message.

In 2023, Qualys published Looney Tunables, another way to get root through an environment variable that reached setuid programs.

[Qualys · CVE-2023-4911 · Oct 3 2023![Qualys advisory for Looney Tunables, CVE-2023-4911](https://wakefield.co/research/glibc-lpe/r10.webp)](https://www.qualys.com/2023/10/03/cve-2023-4911/looney-tunables-local-privilege-escalation-glibc-ld-so.txt)

Then in 2024 Charles Fol found an overflow in glibc’s ISO-2022-CN-EXT converter. His write-up caught our eye because it mentioned `pkexec`, a setuid program we’d been looking at too.

[Lexfo · iconv CVE-2024-2961 · Apr 2024![Another interesting target was pkexec, a setuid binary present in many linux distros. The binary lets you pick the charset for every message it outputs, by setting the CHARSET environment variable.](https://wakefield.co/research/glibc-lpe/r11.webp)](https://www.ambionics.io/blog/iconv-cve-2024-2961-p1)

Someone on Hacker News asked about setuid programs. A glibc maintainer pointed out that no locale used that encoding.

[Hacker News · Apr 21 2024![The charset in question does not have a locale associated with it (it's not even ASCII-transparent), so I don't think it's usable in a local context together with SUID/SGID/AT_SECURE programs.](https://wakefield.co/research/glibc-lpe/r12.webp)](https://news.ycombinator.com/item?id=40103188)

But the point of `OUTPUT_CHARSET` is to let you override the locale’s choice.

The closest match we found was in a February 2026 discussion on oss-security about the environment `telnetd` passed to `login`. Justin Swartz had already spotted the connection between `LANGUAGE`, `OUTPUT_CHARSET` and `iconv`.

[oss-security · Feb 24 2026![by injecting OUTPUT_CHARSET and LANGUAGE, an attacker can persuade gettext that a character set conversion is necessary. This forces gettext to call libc's iconv_open(), and because AT_SECURE is 0, iconv_open() will use an injected GCONV_PATH](https://wakefield.co/research/glibc-lpe/r13.webp)](https://www.openwall.com/lists/oss-security/2026/02/24/1)

The bit that mattered for his example was “because AT\_SECURE is 0.” In our tests it was 1. glibc had already removed `GCONV_PATH`, but we could still see `OUTPUT_CHARSET` in the environment.

In October 2026, just a month before we reported our bug, glibc published an advisory about paths in `LANGUAGE`. It explained why this particular bug didn’t affect setuid programs.

[glibc · GLIBC-SA-2026-0025![GLIBC-SA-2026-0025: accept LANGUAGE environment variable entries that contain '/' ... unless the program is setuid or setgid (AT_SECURE)](https://wakefield.co/research/glibc-lpe/r14.webp)](https://sourceware.org/git/?p=glibc.git;a=blob;f=advisories/GLIBC-SA-2026-0025;hb=HEAD)

The check it described was the one Drepper added in 1998.

When we wrote about [\*sshole](https://sshhole.com), we started with an asterisk Bill Joy put in a password file in 1980. Our favourite part of the job is digging through old commits to see what people were trying to fix. In this case, the 1999 commit that read `OUTPUT_CHARSET` unchecked and the 2020 parser rewrite were 21 years apart. Each made sense on its own.

## Interactive demonstration String termination

Switch to UTF-8 and see where `printf` stops.

OUTPUT\_CHARSET

Your bytes, left in memory after the free

What printf reads, as root

We left out about 16 KB of padding.

## Affected Linux distributions

The attack works when all of these are true:

- The system uses glibc. Debian, Ubuntu, RHEL, Fedora, Amazon Linux, SUSE and Arch all do.
- The glibc version has the two changes the attack relies on, from glibc 2.32 and 2.33. RHEL 8 and Debian 11 have them as backports. Every currently supported distribution we tested has them.
- Translations for at least one language are installed. Desktop installs have them, and so do many servers.

We got root on the systems below. Unless otherwise noted, we used official images with their default settings.

| System                                | Program        | Tries until root                                           |
| ------------------------------------- | -------------- | ---------------------------------------------------------- |
| Debian 12                             | `su`           | About 1 in 2                                               |
| Debian 11                             | `chfn`         | About 1 in 9                                               |
| Debian 13, with any non-C locale      | `su`           | About 1 in 13                                              |
| Ubuntu 20.04 desktop                  | `chfn`         | About 1 in 5                                               |
| Ubuntu 22.04 desktop                  | `sudo`         | About 1 in 2                                               |
| Ubuntu 24.04 and 26.04 desktop        | `su`           | About 1 in 170 to 260, a few seconds                       |
| Amazon Linux 2023                     | `su`, `umount` | About 1 in 2 in a container, 1 in 150 to 500 on a real VM  |
| RHEL 8 family, English install        | `su`           | About 1 in 2                                               |
| RHEL 9 family, English install        | `umount`       | About 1 in 2 in a container, about 1 in 1,500 on a real VM |
| Fedora 45 Workstation                 | `su`, `passwd` | About 1 in 25                                              |
| Arch                                  | `su`, `passwd` | About 1 in 35                                              |
| openSUSE Leap 15.6, with `glibc-lang` | `su`           | About 1 in 20                                              |

A failed try just crashes the program, and the attacker runs it again. On Ubuntu each try takes tens of milliseconds, so even 1 in 250 means root within seconds. The slowest case, RHEL 9 on a real VM, takes about half an hour on average.

On RHEL and its rebuilds, glibc's own translations aren't needed. `su` and `umount` ship their own, inside the signed util-linux package, and that's enough.

**Not affected:**

- Alpine and other musl-based systems. (After [\*sshole](https://sshhole.com), we figured Alpine deserved a break.)
- Ubuntu server and cloud images, unless someone installed a language pack.
- Most container images, which strip translations. One exception we found in our lab: the official `postgres` and `postgis` Docker images install them. There, the database user, or anyone who can run `COPY ... TO PROGRAM` from SQL, becomes root inside the container.
- Amazon Linux 2 and CentOS 7, whose glibc versions are too old for our technique. Amazon still ships the fix for Amazon Linux 2, and you should install it.

## Mitigation

**Update glibc** using your distribution’s package manager. The fix was released on December 8, 2026.

## Also see:

- [Our earlier research: OpenSSH password bypass on musl Linux](https://sshhole.com)
- [glibc advisory GLIBC-SA-2026-0033](https://sourceware.org/git/?p=glibc.git;a=blob;f=advisories/GLIBC-SA-2026-0033;hb=HEAD)
- [The fix: intl: Ignore OUTPUT\_CHARSET in AT\_SECURE programs](https://sourceware.org/git/?p=glibc.git;a=commit;h=360590d3b2339f1418e82806c334a3dffc7313e7)
- [Announcement on oss-security](https://www.openwall.com/lists/oss-security/2026/12/08/8)
- [Browse the two files changed by the patch on GitHub](https://github.com/bminor/glibc/commit/360590d3b2339f1418e82806c334a3dffc7313e7)

For questions about the research, [message us on Signal](https://signal.me/#eu/Bahm1vIx9On-spFJGkPJceaYcprfYCmPDbw4y_rcSCmRbNuVXuJI4bRh4uMc7ey1).
