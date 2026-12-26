---
title: Simpler, Faster, Alternative to Nix
link: https://namios.dev/#
source: hnrss-org
published: 2026-12-26T13:08:10Z
updated: 2026-12-26T13:08:10Z
first_seen: 2026-12-26T15:38:31.930413679Z
authors:
- kunnbb
content: extracted
html: 2026-12-26-simpler-faster-alternative-to-nix.html
remote_preview:
  url: https://namios.dev/og/nami-2.png
---

// Your apps, on any Linux

from nixpkgs import firefox

from aur import spotify

user ada {

packages {

firefox

spotify

}

}

![Firefox](https://namios.dev/hero/firefox.png)![Spotify](https://namios.dev/hero/spotify.png)

The declarative \
 manager for \
Linux and macOS.
---

Packages, dotfiles, environment and services, declared in one file.

How does nami relate to Nix?nami is its own package manager, written in Rust, with [its own language](https://namios.dev/language) for your files. nixpkgs is [one of its sources](https://namios.dev/#sources), next to Flathub, Homebrew, the AUR and language registries. nami installs nixpkgs’ ready-built packages and doesn’t depend on Nix or the Nix language.

/

Source

All nixpkgs Homebrew Flathub Community AUR

Every source

Runs on All Linux macOS

Try

## Version constraints

Prebuilt binaries with isolated dependencies.

terminal

```
$ nami install firefox
✓ Installed firefox 160.0 · in your user.nami · opens from the launcher
$ nami install python3@3.12  # newest 3.12.x
```

## Package sources

user.nami

```
from nixpkgs import ripgrepfrom flathub import com.spotify.Clientfrom cask import visual-studio-codefrom formula import yt-dlpfrom appstore import xcodefrom github.com/ada/tools import lintfrom aur import google-chromefrom pypi import rufffrom ./packages import zed…
```

**nami**

- **nixpkgs** 154,875 packages
- **Flathub** 3,425 apps
- **Homebrew** Formulae and 7,111 Mac apps
- **App Store*Mac*** Your App Store apps
- **Community** Tested on every change
- **AUR*Linux*** 131,544 packages
- **Registries** PyPI, npm, crates.io and more
- **GitHub releases*Linux*** Always the newest
- **Downloads**.deb, .rpm, AppImage

## Plays well with both humans and agents.

[Read about agents](https://namios.dev/docs/nami/agents)

\~/.config/nami/user.nami

```
// on a Mac
from nixpkgs import ripgrep
from cask import visual-studio-code
from formula import blueutil
from appstore import xcode

user ada {
	packages {
		ripgrep
		visual-studio-code
		blueutil
		xcode
	}
}
```

## One declarative file

Packages, aliases, environment and desktop settings. Plain text, versioned in git.

[See the nami language](https://namios.dev/language)

\~/.config/nami/user.nami

```
// your setup, on every computer
from nixpkgs import helix
from aur import google-chrome

user ada {
	packages {
		helix
		google-chrome
	}
	aliases {
		ll "ls -l"
	}
	environment {
		EDITOR "hx"
	}
	settings {
		org.gnome.desktop.interface {
			color-scheme "prefer-dark"
		}
	}
}
```

## Dotfile management

Files in `home/` are symlinked to the same path in your home directory.

[Learn about dotfiles](https://namios.dev/docs/nami/program-settings)

\~/.config/nami

```
├── user.nami       # your apps
└── home/           # linked into place
    ├── .gitconfig
    ├── .zshrc
    └── .config/
        ├── helix/config.toml
        └── zed/settings.json
```

terminal

```
$ nami home adopt ~/.gitconfig ~/.config/helix
✓ 2 files in your setup now
```

## Atomic rollback

Each change creates a generation. Rollback switches a symlink.

terminal

```
$ nami history
● 4  just now    + vlc  · in use
  3  yesterday   + gimp
  2  last week   + firefox, ripgrep
$ nami undo
  − vlc 3.0.24
✓ Back at change 3 · user.nami and nami.lock restored
```

## Project environments

Tools, tasks and services per directory, pinned in nami.lock.

\~/code/shop/project.nami

```
// project.nami, in the project's folder
from nixpkgs import nodejs
from ./services import postgres

project shop {
	packages {
		nodejs 22
	}
	tasks {
		test "npm test"
		dev "npm run dev"
	}
	services {
		postgres
	}
}
```

terminal

```
$ cd shop && nami shell
$ nami run test
```

nami bundle

## Single-file executables

Includes all dependencies, down to glibc. Signed delta updates.

[Learn about nami bundle](https://namios.dev/bundle)

\~/code/myapp

myapp-x86\_64

23.8 MiB

./myapp-x86\_64

- Ubuntu 20.04
- Ubuntu 24.04
- Debian 12
- Fedora 45
- Arch Linux
- openSUSE
- Linux Mint 22.3
- namiOS

## Multi-host sync

Configuration replicated through a git repository.

**laptop** Ubuntu`+ blender`

`github:ada/nami-config`

**desktop** Fedora`+ blender`

## Graphical client

Linux and macOS. Edits the same files.

![Discover in the nami app, with a search for apps and tools, the kinds of app, today's app and the most popular apps, each with Get](https://namios.dev/screens/app/discover.webp)![Discover in the nami app, in dark mode](https://namios.dev/screens/app/discover-dark.webp)

## Tools it replaces

**Package management**

apt, dnf, pacman, Flatpak, Homebrew

`nami install`

**Version pinning**

PPAs, building it yourself

`firefox 150`

**Toolchains**

nvm, pyenv, rbenv, asdf, mise, devbox, devenv, direnv

`project.nami`

**Development services**

Docker Compose

`nami up`

**Ephemeral tools**

npx, pipx run, nix-shell -p

`nami try`

**Dotfiles**

chezmoi, GNU Stow, yadm

`home/`

**Secrets**

sops, agenix

`secret "..."`

**Provisioning**

Setup scripts, Ansible

`nami sync`

**Distribution**

AppImage, Snap, a package per distro

`nami bundle`

## Also included

- **Import from Ubuntu or Nix**`nami import`
- **Custom packages**`package.nami`
- **systemd services**`services`
- **Peer-to-peer folder sync**`Syncthing`
- **Directory activation**`nami hook`
- **Diagnostics**`nami doctor`

## Installation

Linux, or macOS 14 and later.

- Ubuntu
- Debian
- Fedora
- Mint
- Arch
- openSUSE
- Alpine
- Void
- NixOS
- macOS

With the app Command line only

`$ curl -fsSL https://namios.dev/install | sh`

`$ curl -fsSL https://namios.dev/install | sh -s -- --no-app`

Show the install script

namios.dev/install354 lines

```
#!/bin/sh
# nami installer: curl -fsSL https://namios.dev/install | sh
# Downloads the latest release, checks it, and installs it (asks for sudo).
# The package catalog comes from https://namios.dev/menu/nixos-unstable, signed by one of the
# keys below; nami refuses a catalog that isn't.
#
# Options: curl -fsSL https://namios.dev/install | sh -s -- --config <repo>
#   --config <repo>  then set this computer up from your config repo
#                (github:you/nami-config, or any git URL): `nami apply <repo>`
#   --no-app     the command line only, without nami's app (nami-gui), which
#                otherwise comes where there's a desktop. Or NAMI_NO_APP=1:
#                curl -fsSL https://namios.dev/install | NAMI_NO_APP=1 sh
#                Add the app later with: sudo nami install nami-gui
#                Remove it with: sudo nami remove nami-gui
#                (On a Mac the app is nami.app, in Applications: move it to the
#                Trash to remove it.)
set -eu
BASE="https://namios.dev"
CHANNEL="nixos-unstable"
KEY="tray-3:2mdy3XffXu9eaNi6oBseLBb0/wLipqSmsWduhkaaU84="     # what releases are signed with
# Every key nami's releases are signed with (packaging/keys). The computer
# trusts those in use: the release's, and the catalog's when it's one of these
# (they differ while a new key comes in). nami's catalog keys aren't here:
# nami knows them itself, and never takes them for a release.
KEYS="tray-2:uHz+KI06voKMb/xTAfd9nd4d8y008M5x5xWFy/pbpIs= tray-3:2mdy3XffXu9eaNi6oBseLBb0/wLipqSmsWduhkaaU84="

config=""
case ${NAMI_NO_APP:-} in ""|0|no|false) app=1 ;; *) app="" ;; esac
# NAMI_TEST=1: a test computer (a VM, a container). The site counts its
# downloads and update checks as tests' (?via=test), and nami's too: the
# installer leaves /nami/test-computer (namios.dev/privacy), which says so
# from then on, installing again too.
[ ! -e /nix/var/nami/test-computer ] || NAMI_TEST=1
case ${NAMI_TEST:-} in ""|0|no|false) test="" via=install ;; *) test="?via=test" via=test ;; esac
# NAMI_MAC_STORE=volume: on a Mac, /nix as an APFS volume of its own, as earlier installs
# made it, instead of a link to a folder (install-mac.sh).
case ${NAMI_MAC_STORE:-} in volume) mac_store=volume ;; *) mac_store="" ;; esac
while [ $# -gt 0 ]; do
  case $1 in
    -y|--yes) ;;   # nothing to ask any more
    --no-app) app="" ;;
    --config=*) config=${1#--config=} ;;
    --config) [ $# -gt 1 ] || { echo "--config needs your config repo (github:you/nami-config)"; exit 1; }; config=$2; shift ;;
    -h|--help) printf '%s\n' "nami installer." "  --config <repo>  then set this computer up from your config repo (github:you/nami-config)" "  --no-app         the command line only, without nami's app (or NAMI_NO_APP=1)"; exit 0 ;;
    *) echo "unknown option: $1 (try --help)"; exit 1 ;;
  esac
  shift
done

# Colours and redrawing only on a terminal.
if [ -t 1 ] && [ "${NO_COLOR:-}" = "" ]; then
  B=$(printf '\033[1m') D=$(printf '\033[2m') G=$(printf '\033[32m') R=$(printf '\033[31m') Y=$(printf '\033[33m') N=$(printf '\033[0m')
else
  B="" D="" G="" R="" Y="" N=""
fi
say() { printf '  %s\n' "$*"; }
ok() { printf '  %s✓%s %s\n' "$G" "$N" "$*"; }
fail() { printf '  %s✗ %s%s\n' "$R" "$*" "$N"; exit 1; }

# The computer: x86_64 or ARM (aarch64) Linux, or a Mac (a preview: packages and projects).
machine=$(uname -m)
# (An Apple silicon Mac's Terminal under Rosetta says x86_64: it's arm64 all the same.)
[ "$(uname -s)" = Darwin ] && [ "$(sysctl -n sysctl.proc_translated 2>/dev/null)" = 1 ] && machine=arm64
case "$(uname -s)-$machine" in
  Linux-x86_64) system=x86_64-linux tagline="your whole Linux setup in one file" ;;
  Linux-aarch64|Linux-arm64) system=aarch64-linux tagline="your whole Linux setup in one file" ;;
  Darwin-arm64) system=aarch64-darwin tagline="your packages and projects in one file (Mac preview)" ;;
  Darwin-x86_64) system=x86_64-darwin tagline="your packages and projects in one file (Mac preview)" ;;
  *) system="" tagline="" ;;
esac
printf '\n  %snami%s  %s%s%s\n\n' "$B" "$N" "$D" "$tagline" "$N"
[ -n "$system" ] || fail "nami runs on x86_64 and ARM (aarch64) Linux and on Macs for now. This computer is $(uname -s) $(uname -m)."
# A Mac: macOS 14 (Sonoma) or newer, what nixpkgs' programs are made for (since 25.11):
# on an older one they don't start.
if [ "${system#*-}" = darwin ]; then
  macos=$(sw_vers -productVersion 2>/dev/null || echo 0)
  [ "${macos%%.*}" -ge 14 ] 2>/dev/null || fail "nami needs macOS 14 (Sonoma) or newer: the programs it installs are made for it. This Mac has macOS $macos."
fi
# nami's app: nami-gui on Linux (x86_64 and ARM), nami.app on a Mac.
# ARM: memory pages other than 4 KB (Asahi Linux's 16 KB) break some of nixpkgs' programs.
# nami's app hasn't been tried on such a computer: it's left out there unless you add it.
if [ "$system" = aarch64-linux ] && [ "$(getconf PAGESIZE 2>/dev/null || echo 4096)" != 4096 ]; then
  say "${Y}!${N} This computer uses $(( $(getconf PAGESIZE) / 1024 )) KB memory pages (Asahi Linux does). Some programs from nixpkgs are made for 4 KB pages and won't start on it."
  say "  nami's app hasn't been tested with them, so the installer leaves it out."
  app=""
fi
# sha256sum, or a Mac's shasum.
if command -v sha256sum >/dev/null 2>&1; then sha256() { sha256sum "$@"; }; else sha256() { shasum -a 256 "$@"; }; fi
if command -v curl >/dev/null 2>&1; then fetch() { curl -fsSL "$1"; }
elif command -v wget >/dev/null 2>&1; then fetch() { wget -qO- "$1"; }
else fail "The installer needs curl or wget."
fi
if [ "$(id -u)" -eq 0 ]; then SUDO=""
elif command -v sudo >/dev/null 2>&1; then SUDO=sudo
else fail "Run this as root (there's no sudo)."
fi
# A Mac account that isn't an administrator can't use sudo: macOS's own box asks for an
# administrator's name and password instead, once, for all of the installing (as nami's
# app does to uninstall nami). Their account uses nami as any other does: installing
# without sudo goes through nami's daemon.
mac_admin=""
if [ -n "$SUDO" ] && [ "${system#*-}" = darwin ] && ! id -Gn | tr ' ' '\n' | grep -qx admin; then
  mac_admin=1
  say "${Y}!${N} This account ($(id -un)) isn't an administrator, so macOS will ask for an"
  say "  administrator's name and password to install nami."
  echo
fi

version=$(fetch "$BASE/releases/latest$test") || fail "Couldn't reach $BASE. Check your connection and try again."
# A version is a number like 0.25.1: anything else names no release (and goes into paths below).
case $version in
  ""|-*|.*|*..*|*[!0-9A-Za-z.-]*) fail "$BASE doesn't name a version of nami it has; nothing was installed." ;;
esac
[ ${#version} -le 40 ] || fail "$BASE doesn't name a version of nami it has; nothing was installed."
file="nami-$version-$system.tar.gz"
tmp=$(mktemp -d); trap 'rm -rf "$tmp"' EXIT
# ?via=install: the site counts it as a new install, not an update (namios.dev/privacy).
fetch "$BASE/releases/$version/$file?via=$via" > "$tmp/$file" || fail "Downloading nami $version failed. Check your connection and try again."
size=$(du -h "$tmp/$file" | cut -f1 | tr -d " ")   # (a Mac's du pads it: " 15M")
ok "Downloaded nami $version ($size)"
fetch "$BASE/releases/$version/SHA256SUMS" > "$tmp/SHA256SUMS" || fail "Downloading the checksums failed."
fetch "$BASE/releases/$version/SHA256SUMS.sig" > "$tmp/SHA256SUMS.sig" || fail "Downloading the checksums' signature failed."
(cd "$tmp" && [ "$(grep " $file\$" SHA256SUMS | cut -d' ' -f1)" = "$(sha256 "$file" | cut -d' ' -f1)" ]) || fail "The download doesn't match its checksum; nothing was installed."
# key_of <name>: the key of that name, from KEYS.
key_of() { for k in $KEYS; do [ "${k%%:*}" = "$1" ] && { echo "$k"; return 0; }; done; return 1; }
signer() { cut -d: -f1 "$1" | head -1 | tr -d ' \r\n'; }
# The checksums are signed with a key above (as for nami self-update), and
# nothing is installed unless that signature checks: with OpenSSL 3 where
# there is one, else with Perl (a Mac's openssl is LibreSSL, which can't).
# The .sig has a line per key while a new one comes in: the first by a key
# above is the one checked.
tr -d '\r' < "$tmp/SHA256SUMS.sig" > "$tmp/sig.txt"
rel_line=$(while IFS= read -r l || [ -n "$l" ]; do key_of "${l%%:*}" >/dev/null && { echo "$l"; break; }; done < "$tmp/sig.txt") || true
rel_signer=${rel_line%%:*}
[ -n "$rel_signer" ] || rel_signer=$(signer "$tmp/sig.txt")
rel_key=$(key_of "$rel_signer") || rel_key=""
[ -n "$rel_key" ] || fail "The download is signed by ${rel_signer:-nobody}, a key this installer doesn't know; nothing was installed."
# (The context stays tray's, as nami signs and checks it: src/catalog.rs.)
printf 'tray-catalog-v1:%s' "$(sha256 "$tmp/SHA256SUMS" | cut -d' ' -f1)" > "$tmp/msg"
openssl3=""
for o in openssl /opt/homebrew/opt/openssl@3/bin/openssl /usr/local/opt/openssl@3/bin/openssl; do
  command -v "$o" >/dev/null 2>&1 && "$o" pkeyutl -help 2>&1 | grep -q rawin && { openssl3=$o; break; }
done
# Ed25519 (RFC 8032), checked with Perl's own modules alone: key, signature
# (base64) and the message's file; exit 0 if it checks.
cat > "$tmp/ed25519.pl" <<'PERL'
use strict; use Math::BigInt; use Digest::SHA qw(sha512); use MIME::Base64;
my ($pk, $sig, $file) = @ARGV;
my $p = Math::BigInt->new(2)->bpow(255)->bsub(19);
my $L = Math::BigInt->new(2)->bpow(252)->badd("27742317777372353535851937790883648493");
sub m_ { $_[0]->bmod($p) }
sub inv { $_[0]->copy->bmodpow($p - 2, $p) }
sub num { Math::BigInt->from_hex(unpack("H*", scalar reverse $_[0])) }
my $d = m_(Math::BigInt->new(-121665) * inv(Math::BigInt->new(121666)));
my $d2 = m_($d * 2);
my $I = Math::BigInt->new(2)->bmodpow(($p - 1) / 4, $p);
sub add { my ($x1, $y1, $z1, $t1) = @{$_[0]}; my ($x2, $y2, $z2, $t2) = @{$_[1]};
  my $a = m_(($y1 - $x1) * ($y2 - $x2)); my $b = m_(($y1 + $x1) * ($y2 + $x2));
  my $c = m_($t1 * $d2 * $t2); my $e = m_($z1 * 2 * $z2);
  my ($E, $F, $G, $H) = ($b - $a, $e - $c, $e + $c, $b + $a);
  [m_($E * $F), m_($G * $H), m_($F * $G), m_($E * $H)] }
sub mul { my ($s, $P) = @_; my $Q = [map { Math::BigInt->new($_) } 0, 1, 1, 0];
  for my $bit (split //, substr($s->as_bin, 2)) { $Q = add($Q, $Q); $Q = add($Q, $P) if $bit } $Q }
sub point { my $b = shift; return unless length($b) == 32; my $sign = vec($b, 255, 1); vec($b, 255, 1) = 0;
  my $y = num($b); return if $y >= $p;
  my $x2 = m_(($y * $y - 1) * inv(m_($d * $y * $y + 1)));
  my $x = $x2->copy->bmodpow(($p + 3) / 8, $p);
  $x = m_($x * $I) if m_($x * $x - $x2) != 0;
  return if m_($x * $x - $x2) != 0 || ($x == 0 && $sign);
  $x = $p - $x if ($x->is_odd ? 1 : 0) != $sign;
  [$x, $y, Math::BigInt->new(1), m_($x * $y)] }
sub bytes { my ($x, $y, $z) = @{$_[0]}; my $zi = inv($z); $x = m_($x * $zi); $y = m_($y * $zi);
  my $h = substr(("0" x 64) . substr($y->as_hex, 2), -64); my $b = reverse pack("H64", $h);
  vec($b, 255, 1) = 1 if $x->is_odd; $b }
$pk = decode_base64($pk); $sig = decode_base64($sig);
open my $f, '<:raw', $file or exit 1; my $msg = do { local $/; <$f> };
exit 1 unless length($sig) == 64;
my $A = point($pk) or exit 1; my $R = point(substr($sig, 0, 32)) or exit 1;
my $S = num(substr($sig, 32)); exit 1 if $S >= $L;
my $h = num(sha512(substr($sig, 0, 32) . $pk . $msg))->bmod($L);
my $B = point(pack("H64", "58" . ("66" x 31)));
exit(bytes(mul($S, $B)) eq bytes(add($R, mul($h, $A))) ? 0 : 1);
PERL
if [ -n "$openssl3" ]; then
  { printf '\060\052\060\005\006\003\053\145\160\003\041\000'; printf '%s' "${rel_key#*:}" | base64 -d; } > "$tmp/key.der"
  printf '%s' "${rel_line#*:}" | base64 -d > "$tmp/sig"
  verify() { "$openssl3" pkeyutl -verify -pubin -keyform DER -inkey "$tmp/key.der" -rawin -in "$tmp/msg" -sigfile "$tmp/sig" >/dev/null 2>&1; }
elif command -v perl >/dev/null 2>&1 && perl -MMath::BigInt -MDigest::SHA -MMIME::Base64 -e 1 >/dev/null 2>&1; then
  verify() { perl "$tmp/ed25519.pl" "${rel_key#*:}" "${rel_line#*:}" "$tmp/msg"; }
else
  fail "This computer can't check nami's signature: that takes OpenSSL 3 or Perl. Install either one, then run the installer again; nothing was installed."
fi
verify || fail "The download isn't signed by $rel_signer; nothing was installed."
ok "Verified ${D}(signed by namios.dev)${N}"
# The key the catalog is signed with, for setup.sh to trust (nami checks
# the catalog's signature itself), when it's one of KEYS: a catalog from before
# nami's catalog keys (packaging/catalog-keys). Those nami trusts by itself, for
# catalogs alone, so they're never in KEYS: then the release's key goes in.
cat_key=$KEY
# (A Mac's catalog has a channel file of its own, menu/<channel>.<system>, when it's
# made apart from Linux's.)
rev=$(fetch "$BASE/menu/$CHANNEL.$system$test" 2>/dev/null || fetch "$BASE/menu/$CHANNEL$test" 2>/dev/null) && fetch "$BASE/menu/$rev/index-$system.json.xz.sig" > "$tmp/catalog.sig" 2>/dev/null &&
  cat_key=$(key_of "$(signer "$tmp/catalog.sig")") || cat_key=$KEY
tar -xzf "$tmp/$file" -C "$tmp"

test_note="A test computer (installed with NAMI_TEST=1): its update checks and downloads are counted as tests'."
if [ -n "$mac_admin" ]; then
  # All that needs root, in one script, for macOS's box to run as root; its output goes
  # to a file, shown as it comes.
  q() { printf "'%s'" "$(printf '%s' "$1" | sed "s/'/'\\\\''/g")"; }
  {
    echo 'set -u'
    # (Yours again after, whatever happens: the installer cleans up as you.)
    echo "trap $(q "chown -R $(id -u) $(q "$tmp")") EXIT"
    echo "env NAMI_CHANNEL=$(q "$BASE/menu/$CHANNEL") NAMI_KEY=$(q "$cat_key") NAMI_RELEASE_KEY=$(q "$rel_key") NAMI_TEST=$(q "${test:+1}") NAMI_APP=$(q "${app:+1}") NAMI_MAC_STORE=$(q "$mac_store") sh $(q "$tmp/nami-$version/setup.sh") || exit 1"
    echo 'V=$(cd /nix/var/nami && pwd -P) || exit 1'
    # (In state/ once nami's folder is sorted, src/layout.rs.)
    [ -z "$test" ] || echo "S=\$V; [ -f \$V/state/layout ] && S=\$V/state; echo $(q "$test_note") > \"\$S/test-computer\""
    [ -z "$rel_key" ] || [ "$rel_key" = "$cat_key" ] ||
      echo "\"\$V/bin/nami\" update --from $(q "$BASE/menu/$CHANNEL") --trust $(q "$rel_key") 2>&1 | grep '^trusting'"
    echo 'exit 0'
  } > "$tmp/as-admin.sh"
  : > "$tmp/log"
  say "${Y}→${N} Installing nami in /nix ${D}(macOS asks for an administrator's name and password)${N}"
  echo
  /usr/bin/osascript -e 'on run argv' \
    -e 'do shell script ("/bin/sh " & quoted form of item 1 of argv & " >> " & quoted form of item 2 of argv & " 2>&1") with prompt "nami wants to install itself on this Mac." with administrator privileges' \
    -e 'end run' "$tmp/as-admin.sh" "$tmp/log" </dev/null > "$tmp/osascript" 2>&1 &
  asking=$!
  # The log's new lines, indented under ours, until the script is done.
  shown=0
  show() { n=$(wc -l < "$tmp/log" | tr -d ' '); [ "$n" -le "$shown" ] || { sed -n "$((shown + 1)),${n}p" "$tmp/log" | sed "s/^/    ${D}│${N} /"; shown=$n; }; }
  while kill -0 "$asking" 2>/dev/null; do show; sleep 0.3; done
  wait "$asking" && st=0 || st=$?
  show; sed -n "$((shown + 1)),\$p" "$tmp/log" | sed "s/^/    ${D}│${N} /"
  if [ "$st" != 0 ]; then
    grep -q '(-128)' "$tmp/osascript" && fail "Not installed: macOS's box was cancelled. Run the installer again to retry."
    [ -s "$tmp/log" ] && fail "Installing didn't finish (see above). Run the installer again to retry."
    say "${D}$(cat "$tmp/osascript")${N}"
    fail "Not installed: macOS couldn't ask for an administrator's password here. Log in to an administrator's account (or, in Terminal: su <their name>) and run the installer again."
  fi
  V=$(cd /nix/var/nami && pwd -P)
else
if [ -n "$SUDO" ]; then
  say "${Y}→${N} Installing needs your password (sudo):"
  $SUDO -v || fail "Not installed: sudo didn't work."
fi
say "${Y}→${N} Installing nami in /nix"
echo
# setup.sh's own progress, indented under ours.
# (NAMI_APP: a Mac's app, nami.app, comes in the release, and install-mac.sh puts it in
# /Applications unless you said --no-app.)
( $SUDO env NAMI_CHANNEL="$BASE/menu/$CHANNEL" NAMI_KEY="$cat_key" NAMI_RELEASE_KEY="$rel_key" NAMI_TEST="${test:+1}" NAMI_APP="${app:+1}" NAMI_MAC_STORE="$mac_store" \
    sh "$tmp/nami-$version/setup.sh" 2>&1 && echo 0 > "$tmp/status" || echo $? > "$tmp/status" ) | sed "s/^/    ${D}│${N} /"
# 3: / is read-only until a restart makes /nix (Fedora Atomic: install.sh).
[ "$(cat "$tmp/status")" != 3 ] || fail "Not installed yet: restart the computer, then run the installer again."
[ "$(cat "$tmp/status")" = 0 ] || fail "Installing didn't finish (see above). Run the installer again to retry."
# nami's folder: /nami, or /nix/var/nami where / can't hold it (/nix/var/nami reaches it).
V=$(cd /nix/var/nami && pwd -P)
# (Sorted into state/, keys/, cache/ in nami's layout, src/layout.rs; the old names reach them.)
S=$V; [ -f $V/state/layout ] && S=$V/state
[ -z "$test" ] || echo "$test_note" | $SUDO tee "$S/test-computer" >/dev/null
# The release's key too, where the catalog's is another: nami's next
# releases are signed with it (nami self-update), and so is its next catalog.
if [ -n "$rel_key" ] && [ "$rel_key" != "$cat_key" ]; then
  ( $SUDO $V/bin/nami update --from "$BASE/menu/$CHANNEL" --trust "$rel_key" 2>&1 | grep '^trusting' ) | sed "s/^/    ${D}│${N} /"
fi
fi
if [ -n "$rel_key" ] && [ "$rel_key" != "$cat_key" ]; then
  grep -q "\"$rel_key\"" $V/catalog-keys.json 2>/dev/null ||
    say "${R}✗${N} nami doesn't trust ${rel_key%%:*}, which its updates are signed with. Add it with: ${B}sudo nami update --from $BASE/menu/$CHANNEL --trust $rel_key${N}"
fi
echo
ok "${B}nami $version is installed.${N}"
# nami's app (nami's window), where there's a desktop to show it on, unless
# you said --no-app: `nami install nami-gui` puts its recipe (from nami's
# examples) in /etc/nami/packages and lists it in /etc/nami/system.nami. Once
# taken out (`sudo nami remove nami-gui`, which leaves the recipe), it stays
# out, here and in updates.
# A desktop: one in use, or one to log in to (Wayland's or X11's: either is enough).
has_desktop() {
  [ -n "${XDG_CURRENT_DESKTOP:-}${WAYLAND_DISPLAY:-}${DISPLAY:-}" ] && return 0
  for f in /usr/share/wayland-sessions/*.desktop /usr/share/xsessions/*.desktop; do [ -e "$f" ] && return 0; done
  return 1
}
gui=""
if [ "${system#*-}" = darwin ]; then
  # A Mac's: nami.app, in Applications now unless you said --no-app (install-mac.sh), when
  # this release has it.
  if [ "$(/usr/libexec/PlistBuddy -c 'Print :CFBundleIdentifier' /Applications/nami.app/Contents/Info.plist 2>/dev/null)" = dev.namios.nami ]; then
    gui=mac-installed
    ok "nami's app is in your Applications folder (${B}nami${N})"
  elif [ -d "$tmp/nami-$version/nami.app" ]; then
    gui=mac-skipped
  fi
elif [ "$system" != x86_64-linux ] && ! grep -q " nami-gui-$version-$system.tar.gz\$" "$tmp/SHA256SUMS"; then
  # (An ARM release made without ARM's app has nothing to offer. x86_64's always has it:
  # packaging/publish.sh makes none without it.)
  :
elif grep -qE '^[[:space:]]*(-[[:space:]]*["'"'"']?(\./packages/|/etc/nami/packages/)?nami-gui["'"'"']?[[:space:]]*(#.*)?|(packages[[:space:]]+)?nami-gui([[:space:]]+(//|\{).*)?)$' /etc/nami/system.nami /etc/nami/system.nami.yaml 2>/dev/null; then
  gui=installed   # (setup.sh brought it up to date)
elif [ -z "$app" ] || [ -d /etc/nami/packages/nami-gui ]; then
  gui=skipped
elif has_desktop; then
  say "${Y}→${N} Installing nami's app"
  ( $SUDO "$V/bin/nami" install nami-gui 2>&1 && echo 0 > "$tmp/status" || echo 1 > "$tmp/status" ) | sed "s/^/    ${D}│${N} /"
  if [ "$(cat "$tmp/status")" = 0 ]; then
    gui=installed
    ok "nami's app is in your app menu (${B}nami-gui${N})"
  else
    gui=skipped
    say "${R}✗${N} The app didn't install (see above). nami works without it."
  fi
fi
if [ -n "$config" ]; then
  # As you, not root: the repo becomes your ~/.config/nami. Its
  # The computer's file (its folder, named after it) goes to the computer through nami's daemon (admins).
  say "${Y}→${N} Setting this computer up from ${B}$config${N}"
  echo
  if [ "$(id -u)" -eq 0 ] && [ -n "${SUDO_USER:-}" ] && [ "$SUDO_USER" != root ]; then
    as_you="sudo -u $SUDO_USER -H"
  else
    as_you=""
  fi
  # stdin is this script (curl | sh): git and ssh ask on the terminal itself.
  ( $as_you $V/bin/nami apply "$config" </dev/null 2>&1 && echo 0 > "$tmp/status" || echo 1 > "$tmp/status" ) | sed "s/^/    ${D}│${N} /"
  echo
  if [ "$(cat "$tmp/status")" = 0 ]; then
    ok "Set up from $config"
  else
    say "${R}✗${N} Setting up from $config didn't finish (see above). nami is installed; retry with: ${B}nami apply $config${N}"
  fi
fi
case $system in *-linux)
  say "  Open a new terminal, then try: ${B}nami install firefox${N}"
  say "  Log out and back in once, so your app menu shows nami's apps."
  ;; *)
  # (A Mac: programs for the terminal for now; nami doesn't put the apps it installs in
  # /Applications yet, only its own.)
  say "  Open a new terminal, then try: ${B}nami install ripgrep${N}"
esac
say "  New to nami? ${B}$BASE/docs/nami/first-apps${N}"
case $gui in
  installed) say "  ${D}Don't want the app? Remove it with: sudo nami remove nami-gui${N}" ;;
  skipped) say "  ${D}Want the app? Add it with: sudo nami install nami-gui${N}" ;;
  mac-installed) say "  ${D}Don't want the app? Move nami from Applications to the Trash.${N}" ;;
  mac-skipped) say "  ${D}Want the app? Run the installer again without --no-app.${N}" ;;
esac
if [ -n "$mac_admin" ]; then
  say "  ${D}Uninstall nami again from nami's app: nami › Uninstall nami… (it asks for an administrator)${N}"
else
  say "  ${D}Uninstall nami again with: sudo nami self-uninstall${N}"
fi
echo
```

alphanami is alpha software: most things work, some may not yet, and you can undo every change.

Other downloads: [tarball](https://namios.dev/releases/0.41.0/nami-0.41.0-x86_64-linux.tar.gz) · [checksums](https://namios.dev/releases/0.41.0/SHA256SUMS)

[Install nami, step by step](https://namios.dev/docs/nami/install)

## namiOS

01namiOS

**An immutable, declarative, agent-first Linux distribution, built on nami**

The whole computer from one file: the desktop, apps and settings, ready from the first start.

02nami

**For the distribution you already have**

Keep Ubuntu, Fedora, Mint or Arch, and add nami on top.

for Ubuntu, Fedora, Mint and Arch
