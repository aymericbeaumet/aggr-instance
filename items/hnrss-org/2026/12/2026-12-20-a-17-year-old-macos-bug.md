---
title: A 17 year old macOS bug
link: https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug
source: hnrss-org
published: 2026-12-20T18:11:16Z
updated: 2026-12-20T18:11:16Z
first_seen: 2026-12-21T00:20:44.898413820Z
authors:
- todsacerdoti
content: extracted
html: 2026-12-20-a-17-year-old-macos-bug.html
remote_preview:
  url: https://blog.yossarian.net/assets/consensual.png
---

## ENOSUCHBLOG

## *Programming, philosophy, pedaling.*

- [Home](https://blog.yossarian.net/)
- [Tags](https://blog.yossarian.net/tags)
- [Series](https://blog.yossarian.net/series)
- [Favorites](https://blog.yossarian.net/favorites)
- [Archive](https://blog.yossarian.net/archive)
- [Main Site](https://yossarian.net)
- [TILs](https://yossarian.net/til)

* * *

## *Dec 20, 2026*     Tags: [c](https://blog.yossarian.net/tags#c), [programming](https://blog.yossarian.net/tags#programming), [reverse-engineering](https://blog.yossarian.net/tags#reverse-engineering)

* * *

This is a short writeup of a bug that my colleague [Konsti](https://github.com/konstin) hit recently. As far as I can tell, it’s been lurking in macOS since 2009 (or 2001, depending on how you count).

**TL;DR**: There’s a 17 year old bug in macOS’s `install -C` that can make pre-existing HFS-compressed files appear empty when they aren’t. More generally, copying or clearing file flags with APIs like [`chflags(2)`](https://manp.gs/mac/2/chflags) and [`fchflags(2)`](https://manp.gs/mac/2/fchflags) can result in transparently compressed files appearing empty.

## Background

To understand how this bug manifested, we first need to go on a bit of a detour. If you don’t care at all about eMudhra or macOS’s unique[^1] decision to have two separate trust stores, you can skip right to [the failure](https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug#the-failure).

In my day job I work on [uv](https://github.com/astral-sh/uv), along with the rest of [Astral](https://github.com/astral-sh)’s toolchain. My role includes doing a lot of cross-cutting security work that touches much of our CI/CD and infrastructure.

Like many people, my job has been exciting recently. One of the more notable sources of excitement has been the [eMudhra intermediate CA compromise](https://emudhra.we-have-a-problem.com), which impacted virtually every HTTPS client on the Internet[^2].

These compromised intermediates get trusted via their roots, which are (or were) embedded into all of the major root programs[^3] *as well as* copied into various bundles derived from the root programs. The most notable examples of the latter category are the projects like [certifi](https://certifi.io) and cURL’s [cacert](https://curl.se/docs/caextract.html), both of which are derived from Mozilla’s root program[^4].

So, fully mitigating the impact of eMudhra on any given host requires patching both root programs *and* any embedded CA bundles that might be floating around. The former is typically done through OS updates, while the latter typically requires updating the program that embeds the CA bundle *or* configuring the program to use a non-embedded root of trust[^5].

In the context of Astral, that meant ensuring that all of our CI/CD runners (which are orchestrated through [GitHub Actions](https://github.com/features/actions)) had patched both their root programs *and* any embedded CA bundles[^6].

Fortuately, this process was largely handled for us by OS updates, at least on Windows and Linux:

- Windows receives root program updates, including distrust notices for compromised CAs, through its [Certificate Trust List](https://learn.microsoft.com/en-us/windows/win32/seccrypto/certificate-trust-list-overview) mechanism. Windows performs these in the background without requiring a reboot or any other intervention.

- Linux distributions do not have root programs *per se*. Instead, they typically rely on a `ca-certificates` or similar package that contains a copy of Mozilla’s CA bundle. Updates are then typically handled through normal package management, e.g. `apt upgrade`. GitHub (and other runner providers) can then bake those updates into their runner images, ensuring that the distribution’s own CA bundle is relativelty up-to-date.

Unfortunately, macOS is *special*. It has not one, but *two* different trust stores:

- There’s the [Trust Store](https://support.apple.com/en-us/103272), which is seeded with CA certificates through Apple’s [root program](https://github.com/apple/apple-root-program). This store gets used if you use Apple’s built-in networking or security APIs, e.g. those in `Network.framework` and `Security.framework`.

  Like the CTL mechanism for Windows, macOS has an online update mechanism for the Trust Store.

- Apple *also* ships a certificate bundle as `/etc/ssl/cert.pem`. This store gets used in much of Apple’s command-line userspace, including (inter alia) `curl` and `git`. Based on this file’s header, it appears to come from OpenBSD originally[^7].

  *Unlike* the Trust Store, Apple appears to have no online update mechanism for this certificate bundle. Or more precisely, Apple appears to have no update mechanism *at all* for this bundle, except for rolling [entire releases of macOS](https://support.apple.com/en-us/149555).

This second store is the source of all of our pain: Apple rolled out Trust Store revocations for the eMudhra intermediates *relatively* quickly, but their `/etc/ssl/cert.pem` bundle remained outdated (and therefore vulnerable) for well over a month[^8].

During that month, except where (partially) mitigated by downstreams like Homebrew, macOS’s command-line userspace was trivially vulnerable to the worst key compromise incident in the Web PKI’s history.

## deMudhra

To mitigate[^9] this on Astral’s macOS CI/CD, we added our own [“deMudhra” GitHub Action](https://github.com/astral-sh/github-actions/blob/a955efcafce3c30476f5b08a42bdc7384b8df17e/demudhra/action.yml), extended from Viktor Szakats’ [mitigation for cURL’s CI/CD](https://github.com/curl/curl/blob/f0da5390ad9d380807cc83e600196809df8bb96b/.github/actions/macos-fix-certs/action.yml).

The action performs three defensive[^10] patches:

1. It removes the parent root CA certificates[^11] from Homebrew’s `ca-certificates`,
2. It removes those same certificates from the system’s `/etc/ssl/cert.pem`, *and*
3. It uses macOS’s `security` command to ensure that the compromised intermediates themselves are properly distrusted in the Trust Store.

(2) is the source of our bug. Here’s the sum total of it:

```sh
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
# https://emudhra.we-have-a-problem.com/#macos-curl
subjects=(
    '/C=IN/OU=emSign PKI/O=eMudhra Technologies Limited/CN=emSign ECC Root CA - G3'
    '/C=US/OU=emSign PKI/O=eMudhra Inc/CN=emSign ECC Root CA - C3'
    '/C=US/OU=emSign PKI/O=eMudhra Inc/CN=emSign Root CA - C1'
    '/C=GB/ST=Greater Manchester/L=Salford/O=Comodo CA Limited/CN=AAA Certificate Services'
)

tmp="$(mktemp)"
trap 'rm -f "$tmp"' EXIT

BLOCKED_SUBJECTS="$(printf '%s\n' "${subjects[@]}")" awk '
    BEGIN {
    count = split(ENVIRON["BLOCKED_SUBJECTS"], names, "\n")
    for (i = 1; i <= count; i++) blocked["=== " names[i]] = 1
    }
    /^(===|###) / { skip = ($0 in blocked) }
    !skip
' /etc/ssl/cert.pem > "$tmp"
grep -q '^-----BEGIN CERTIFICATE-----' "$tmp"
sudo install -C -m 0644 -o root -g wheel "$tmp" /etc/ssl/cert.pem
```

In English: we make a temporary copy of `/etc/ssl/cert.pem`, and remove any certificates (as PEM blobs) that match our offending root CA list. We then use `install -C` to copy that patched bundle back to `/etc/ssl/cert.pem`.

## The failure

The action above worked well for several weeks. Then, we began to see errors like this one:

```sh
1
2
3
4
5
6
Error: fatal: unable to access 'https://github.com/astral-sh/astral-codec/':
error setting certificate verify locations:  CAfile: /etc/ssl/cert.pem CApath: none
The process '/opt/homebrew/bin/git' failed with exit code 128
Waiting 11 seconds before trying again
Removing auth
Error: The process '/opt/homebrew/bin/git' failed with exit code 128
```

That error is coming from Homebrew’s build of Git, which links against the macOS-supplied version of libcurl, which in turn uses the macOS-supplied version of LibreSSL, which in turn uses macOS’s certificate bundle and *not* the Trust Store.

![](https://blog.yossarian.net/assets/ssl.jpg)

## The bug

If we [look at the source](https://github.com/curl/curl/blob/fdb8a789d2b446b77bd7cdd2eff95f6cbc814cf4/lib/vtls/openssl.c#L3374-L3384) for that version of libcurl, we can see that it’s failing after `X509_STORE_load_locations` fails *and* cURL loaded neither a native CA store nor its own vendored CA bundle.

```sh
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
/* tell OpenSSL where to find CA certificates that are used to verify the
    server's certificate. */
if(!X509_STORE_load_locations(store, ssl_cafile, ssl_capath)) {
    if(!imported_native_ca && !imported_ca_info_blob) {
        /* Fail if we insist on successfully verifying the server. */
        failf(data, "error setting certificate verify locations:"
            "  CAfile: %s CApath: %s",
            ssl_cafile ? ssl_cafile : "none",
            ssl_capath ? ssl_capath : "none");
        return CURLE_SSL_CACERT_BADFILE;
    }
    else {
        infof(data, "error setting certificate verify locations,"
            " continuing anyway");
    }
}
```

We know that we’re not using the native CA store or the vendored CA bundle, so `X509_STORE_load_locations` is our failure source. And that function (primarily) fails under two conditions, neither of which makes sense in our context:

1. Neither input is openable/readable. But in this case we know that `ssl_cafile` is definitely set to a file that exists (`/etc/ssl/cert.pem`) and is readable.
2. One of the inputs is malformed, e.g. has a certificate that cannot be parsed (invalid PEM, invalid X.509 within the PEM, etc.). But local testing against the same PEM contents as that build of macOS show that our patching operation is correct, and produces a valid bundle that `X509_STORE_load_locations` accepts.

So, *why* does `X509_STORE_load_locations` think that a file that definitely exists and is definitely valid is neither?

## Root causing

The first (and really only) hint for the root cause was in the timing of the failure.

In particular: we observed that only *some* macOS CI runs failed, and those that *did* fail were on image versions like [`macos-26-arm64 20261207.0551.1`](https://github.com/actions/runner-images/releases/tag/macos-26-arm64%2F20261207.0551).

So, what changed in that image version? The big thing is that GitHub updated the image to macOS 26.7.3, which is the first version to include Apple’s own `/etc/ssl/cert.pem` patch.

But this makes *even less* sense! A quick check confirms that Apple’s patch is **byte-for-byte identical** to the patch we would have applied, meaning that `install -C` **should** be entirely a no-op[^12]. How can a no-op cause a failure?

Here’s what the [`install(1)`](https://manp.gs/mac/1/install#C) actually says for `install -C`:

> Copy the file. If the target file already exists and the files are the same, then do not change the modification time of the target. If the target’s file flags and mode need not to be changed, the target’s inode change time is also unchanged.

The mention of “file flags” is suspicious. Maybe we’re wrong about `-m 0644 -o root -g wheel` being a no-op as well?

```plaintext
1
2
% ls -l /etc/ssl/cert.pem
-rw-r--r--  1 root  wheel  322786 Dec 11 01:42 /etc/ssl/cert.pem
```

…which looks normal, and consistent with a no-op.

But it turns out “file flags” refers to something else: it’s not the mode and user/group ownership, but rather [BSD’s file flags](https://man.freebsd.org/cgi/man.cgi?chflags), which macOS inherits from the BSD side of its family tree[^13]. To see those, we need the non-POSIX `-O` option:

```plaintext
1
2
% ls -lO /etc/ssl/cert.pem
-rw-r--r--  1 root  wheel  compressed 322786 Dec 11 01:42 /etc/ssl/cert.pem
```

…`compressed` is not a documented flag in macOS’s [`chflags(1)`](https://manp.gs/mac/1/chflags)! Where is it coming from?

### Filesystem compression

As an end user of macOS, I always assumed that filesystem compression, if there was any, would be handled entirely transparently by the system. It turns out that’s mostly but not entirely true.

Filesystem compression on macOS, sometimes called HFS compression[^14], appears to have been added to the OS [in 2009, with 10.6](https://en.wikipedia.org/wiki/Mac_OS_X_10.6_Snow_Leopard). For reasons that are not entirely clear to me, Apple chose to implement filesystem compression as follows:

1. If a file is compressed at the filesystem level, it gets marked with `UF_COMPRESSED`, which `ls -lO` will show as `compressed`.
2. Compressed files have an empty data fork, and instead store their compressed form in one of two ways:

   1. If the compressed form is small, it gets stored directly on the file as the value of the `com.apple.decmpfs` xattr.
   2. If the compressed form is large, it gets stored on the file’s *resource fork*[^15].

Annoyingly, macOS goes out of its way to hide these internals from [`xattr(1)`](https://manp.gs/mac/1/xattr). But we can use `XATTR_SHOWCOMPRESSION` with [`listxattr(2)`](https://manp.gs/mac/2/listxattr) and [`getxattr(2)`](https://manp.gs/mac/2/getxattr) to inspect compressed files directly:

```plaintext
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
import ctypes
import struct
import sys

libc = ctypes.CDLL("/usr/lib/libSystem.B.dylib")
path = sys.argv[1].encode()

# <sys/xattr.h>
XATTR_SHOWCOMPRESSION = 0x0020

size = libc.listxattr(path, None, 0, XATTR_SHOWCOMPRESSION)
buf = ctypes.create_string_buffer(size)
libc.listxattr(path, buf, size, XATTR_SHOWCOMPRESSION)
print("Hidden xattrs:", [x.decode() for x in buf.raw.split(b"\x00") if x])

# Read and parse the 16-byte com.apple.decmpfs header
attr = b"com.apple.decmpfs"
dsize = libc.getxattr(path, attr, None, 0, 0, XATTR_SHOWCOMPRESSION)
dbuf = ctypes.create_string_buffer(dsize)
libc.getxattr(path, attr, dbuf, dsize, 0, XATTR_SHOWCOMPRESSION)

magic, comp_type, orig_size = struct.unpack("<4sIQ", dbuf.raw[:16])
print(
    f"Magic: {magic} | Compression Type: {comp_type} | Uncompressed Size: {orig_size} bytes"
)
```

Then, we get:

```c
1
2
3
% uv run xattrdump.py /etc/ssl/cert.pem
Hidden xattrs: ['com.apple.ResourceFork', 'com.apple.decmpfs']
Magic: b'fpmc' | Compression Type: 8 | Uncompressed Size: 322786 bytes
```

The compression types are not part of any public API but 8 appears to be LZVN, which I have [some experience with](https://github.com/woodruffw/lzfse.rb). Unfortunately, it’s not *exactly* LZFSE/LZVN: it’s an additional wrapper format with some chunking that’s beyond the scope of this (already too long) blog post.

Still, if you want to poke at it yourself, you can use the old `..namedfork` trick to get at the raw (compressed) data[^16]:

```c
1
2
% file /etc/ssl/cert.pem/..namedfork/rsrc
/etc/ssl/cert.pem/..namedfork/rsrc: data
```

What does all of this tell us? It tells us that HFS compression is not *fully* transparent to macOS’s userspace: system calls that do regular file I/O branch on states like `UF_COMPRESSED`, and failing to handle (or propagate) those states correctly can result in reading the wrong data for a file.

### Back to `install`

To recap:

1. The initial failure happens in `git`, when it uses `libcurl` to perform an HTTPS request.
2. `libcurl` fails on a call to `X509_STORE_load_locations` with a set of preconditions that appear impossible (given that `cert.pem` exists, is readable, and is well-formed).
3. The last step to modify `cert.pem` is our `install -C` invocation, and `cert.pem` is *suspiciously* also one of these transparently compressed files.

So, how does `install -C` work here? Thankfully, we can [look directly at the code](https://github.com/apple-oss-distributions/file_cmds/blob/659a8a301e2acf0343f8b8673a154a2ca4d07084/install/xinstall.c#L1184-L1198):

```c
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
if (!dounpriv && !devnull && (flags & SETFLAGS ||
    (from_sb.st_flags & ~UF_NODUMP) != to_sb.st_flags) &&
    fchflags(to_fd,
    flags & SETFLAGS ? fset : from_sb.st_flags & ~UF_NODUMP)) {
  if (flags & SETFLAGS) {
    if (errno == ENOTSUP)
      warn("%s: chflags", to_name);
    else {
      serrno = errno;
      (void)unlink(to_name);
      errno = serrno;
      err(EX_OSERR, "%s: chflags", to_name);
    }
  }
}
```

This is (nearly) the last thing in the `install(...)` function, and it conspicuously happens regardless of the result of `compare(...)`.

In other words: `install -C` attempts to set the file flags on the destination to match the source, **even if the file contents are identical**. But that isn’t correct in this case, because only the destination has `UF_COMPRESSED`, and macOS only knows to read the compressed data when that flag is set.

I originally found this hard to wrap my head around. So here’s a concrete example outside of `/etc/ssl/cert.pem` that demonstrates the bug:

```sh
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
# 128KB of 'x', uncompressed (including newlines)
jot -b x 65536 > uncompressed

# transparently compress the uncompressed file into a compressed one
# `tar --hfsCompression` was the easiest
tar -cf - uncompressed | tar --hfsCompression -s '/uncompressed/compressed/' -xf -

# the two compare equivally and have the same size,
# despite having different block counts
cmp uncompressed compressed && echo "'uncompressed' and 'compressed' have identical contents"
stat -f "uncompressed: %z bytes, %b blocks" uncompressed
stat -f "compressed: %z bytes, %b blocks" compressed

# trigger the bug
install -C uncompressed compressed

# 'compressed' now appears empty because UF_COMPRESSED has been cleared
stat -f "compressed after install -C: %z bytes, %b blocks" compressed
```

If you run that on a macOS host, you’ll see something like this:

```sh
1
2
3
4
'uncompressed' and 'compressed' have identical contents
uncompressed: 131072 bytes, 256 blocks
compressed: 131072 bytes, 8 blocks
compressed after install -C: 0 bytes, 8 blocks
```

In English: the `uncompressed` and `compressed` files have identical contents, just with different representations. However, `install -C` looks at whether it needs to copy `uncompressed` to `compressed`, it naively copies the former’s file flags onto the latter. This leaves `compressed`’s actual data in an orphaned state: the file appears empty because it has no `UF_COMPRESSED`, despite the compressed data still being present on the file’s xattrs.

Amusingly, this **also makes `install -C` non-idempotent**: running `install -C uncompressed compressed` will produce the expected readable data in `compressed` since the files no longer compare equally, effectively “fixing” the first `install -C` by fully copying the uncompressed data over[^17] while keeping `UF_COMPRESSED` cleared.

### Working around the bug

For our “deMudhra” action, we decided to skip `install -C` entirely when the patched bundle is identical to `/etc/ssl/cert.pem`. Abbreviated:

```sh
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
# On macOS, install -C can clear UF_COMPRESSED on an identical bundle,
# making it read as empty. Only run install when the contents differ.
bundle_changed() {
    local status=0
    cmp -s "$tmp" "$1" || status=$?
    if (( status > 1 )); then
    echo "Could not compare the filtered CA bundle with $1" >&2
    exit "$status"
    fi
    (( status == 1 ))
}

# same patch as before

if bundle_changed /etc/ssl/cert.pem; then
    sudo install -m 0644 -o root -g wheel "$tmp" /etc/ssl/cert.pem
fi
```

Interestingly, we could have *also* fixed this through [`chflags(1)`](https://manp.gs/mac/1/chflags), since it *does* accept the `compressed` flag despite not documenting it:

```sh
1
sudo chflags compressed /etc/ssl/cert.pem
```

However, this would have been risky: that flag appears to be entirely undocumented, and it could *also* break the file in a bizarre way if Apple ever decided to *remove* `UF_COMPRESSED` from `/etc/ssl/cert.pem`. [XNU appears to have a guard](https://github.com/apple/darwin-xnu/blob/2ff845c2e033bd0ff64b5b6aa6063a1f8f65aa32/bsd/kern/decmpfs.c#L932) for setting `UF_COMPRESSED` on uncompressed files that lack the proper xattr(s), but it’s not documented at all.

## Summary

![](https://blog.yossarian.net/assets/consensual.png)

In summary: HFS compression is strange! It’s mostly transparent to macOS’s userspace, but not always. In particular, the disconnect between the `UF_COMPRESSED` and xattr states means that it’s easy for tooling, even official macOS tools like [`install(1)`](https://manp.gs/mac/1/install#C) to produce inconsistent file states by accident.

Depending on how you count, this bug has been lurking in macOS for either 17 years, or since (nearly) the begining of OS X itself:

- As best I can tell, [`install(1)`](https://manp.gs/mac/1/install#C) was introduced to OS X in 10.1, which had [nearly the same `fchflags` call in it](https://github.com/apple-oss-distributions/file_cmds/blob/4fb5c8ca8be6409db9adac37e65ac4a29a5e9149/install/xinstall.c#L397-L405). 10.1 was released in 2001, so the precondition for this bug has existed for at least 25 years.
- HFS compression was introduced in OS X 10.6, which was released in 2009. However, [`install(1)`](https://manp.gs/mac/1/install#C) was not updated to accomodate the new `UF_COMPRESSED` flag. In a more precise sense, then, the bug has existed for about 17 years.

I *think* Apple could fix this by having [`install(1)`](https://manp.gs/mac/1/install#C) properly check for the presence of `UF_COMPRESSED` on the destination before clobbering it with the source’s flags. Alternatively, *clearing* the `UF_COMPRESSED` flag on a file should probably cause XNU to decompress it immediately, rather than leaving the file in a “visibly empty but with orphaned compressed data” state. I suspect the latter would be a more systematic fix.

## Other resources

I came across a lot of interesting stuff while researching this. It turns out quite a few other people have stumbled into Apple’s `decmpfs`, and have made various inroads into understanding it. Interestingly, none of them appear to have hit this particular `install -C` bug.

In no particular order:

- [Last Week on My Mac: Compressed Uncompressed Files](https://eclecticlight.co/2026/06/21/last-week-on-my-mac-uncompressed-compressed-files/). This one is interesting because the author found files with the `com.apple.decmpfs` extended attribute set but *without* `UF_COMPRESSED`, suggesting that some other part of macOS is capable of producing inconsistent states here.

- The [fileXray user manual](https://web.archive.org/web/20200716054640/https://filexray.com/fileXray.pdf) has some details on the resource fork chunk format that `decmpfs` uses. As far as I can tell fileXray itself is not on the Internet anymore.

- XNU’s [`bsd/sys/decmpfs.h`](https://github.com/apple-oss-distributions/xnu/blob/f6217f891ac0bb64f3d375211650a4c1ff8ca1ea/bsd/sys/decmpfs.h#L4) header shows some basic information about the layout of the `com.apple.decmpfs` extended attribute, but notes that the compression types themselves are hidden in `AppleFSCompression`.

- There’s a Rust implementation of `decmpfs` under [`forensicnomicon::decmpfs`](https://docs.rs/forensicnomicon/latest/forensicnomicon/decmpfs/), although I haven’t looked at it at all.

- Other related tools and work include [`applesauce`](https://github.com/Dr-Emann/applesauce) and [`afsctool`](https://github.com/RJVB/afsctool).

* * *

 Discussions: [Mastodon](https://infosec.exchange/@yossarian/117819897943149071) [Bluesky](https://bsky.app/profile/yossarian.net/post/3n54lijg4qa2f) [Reddit](https://www.reddit.com/r/enosuchblog/comments/1ypkiv7/a_17_year_old_macos_bug/)

[^1]: Putting it nicely.

[^2]: The “how” of the eMudhra CA compromise is not particularly relevant to this post, and is covered in admirable detail elsewhere. Suffice it to say: you should not be able to count a private key on one hand.

[^3]: A “root program” in the concept of a PKI like the Web PKI is a governance body that manages the root of trust for its larger organization or corporation. Mozilla, Google, Apple, Microsoft, &c. all run their own root programs, with a degree of collaboration through the [Common CA Database](https://www.ccadb.org).

[^4]: This latter group is a source of considerable pain, as developers often embed these bundles directly into their applications. This means that any root or intermediate compromise can’t be addressed by an OS update alone, and is why the eMudhra compromise is going to be troublesome for years to come.

[^5]: Meaning either the OS-supplied root program, or an externally managed bundle that’s been patched. The latter is what [Homebrew](https://brew.sh) does: the [ca-certificates](https://formulae.brew.sh/formula/ca-certificates) formula provides a CA bundle, and other formulae can depend on it to get an up-to-date set of trusted CAs.

[^6]: Or at least, all CA bundles that we believe are reachable through normal CI/CD activity, like building and running tests.

[^7]: On my machine: `# $OpenBSD: cert.pem,v 1.22.2.1 2021/09/30 18:28:20 deraadt Exp $`. Apple has definitely patched it more recently than 2021.

[^8]: Why? It’s not entirely clear, but one of the explanations I’ve seen floated is that Apple considers the entire command-line userspace of macOS to be unsupported for end-user purposes and thus has never really prioritized this weird little corner of it. I don’t know whether or not to believe this, given (1) how much of Apple’s business is developer machines, and (2) the fact that the XCode CLT *explicitly* distributes `curl`, `git`, and so forth. It’s clearly an supported part of their userspace to *some* degree.

[^9]: Ideally, GitHub Actions would have mitigated this for us by patching `/etc/ssl/cert.pem` directly in their own macOS base images. Unfortunately, this [took them a while to do](https://github.com/actions/runner-images/issues/15228), while also not carrying Homebrew’s own mitigations.

[^10]: Defensive in the sense that, on a mostly updated runner, only a subset (or none) of these patches would actually be needed. But Astral relies on both GitHub and third-party runner services to keep the macOS images properly patched, so we want additional guarantees.

[^11]: Recall that the eMudhra incident involves compromised *intermediates*, not roots. But when all you have is a trusted CA store without any ability to distrust intermediates, you need to apply the nuclear option of distrusting the parent CA certificates that the intermediates chain to. This does, of course, break real, legitimate chains that would not have required the compromised intermediates.

[^12]: The macOS manpages explicitly state that `install -C` does not modify the target if it’s identical to the source, not even for mtime, if the two are identical.

[^13]: It’s worth remembering that macOS is *really* weird under the hood, thanks to Darwin’s unique genealogy.

[^14]: Despite its name, HFS compression works on both HFS+ and APFS, but appears to never have worked on the much older HFS.

[^15]: To my understanding, resource forks are just a flavor of xattr on modern macOS. So the difference here is less “xattr or not” and more “where the data is actually stored,” with the deciding factor perhaps being that `com.apple.decmpfs` is typically small and therefore embedded directly in the file’s B-tree record per `XATTR_DATA_EMBEDDED`.

[^16]: This works fine in this case because `cert.pem` is large enough that the resource fork contains the compressed data. If it was smaller, the fork’s payload would be empty.

[^17]: I suspect this non-idempotency also results in a leak of the original compressed data, since nothing (?) ever garbage collects the `com.apple.decmpfs` and `com.apple.ResourceFork` xattrs. In effect this means the file ends up carrying two copies of its data, one potentially stale. I imagine this could be useful to people doing digital forensics.
