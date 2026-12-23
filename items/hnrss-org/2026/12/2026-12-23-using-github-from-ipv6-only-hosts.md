---
title: Using GitHub from IPv6-only hosts
link: https://bitblueten.de/posts/2026-01-24-github-ipv6/
source: hnrss-org
published: 2026-12-23T07:02:00Z
updated: 2026-12-23T07:02:00Z
first_seen: 2026-12-23T17:51:05.916985433Z
authors:
- mohaera
content: extracted
html: 2026-12-23-using-github-from-ipv6-only-hosts.html
remote_preview:
  url: https://bitblueten.de/images/stundenblume_hu_c09b2568a2b1b8bf.webp
  alt: brand image
---

## (or: living in the present, trapped in the past)

IPv6 has been around for roughly forever™, yet in the year 2026 GitHub still behaves like the internet ends at 0.0.0.0/0. So I set up a shiny new IPv6-only host (because I enjoy modern networking), typed `git clone` out of pure habit… and nothing happened. No error worth mentioning, no timeout I could do anything with. HTTPS just goes nowhere.

So the great searching began. Here’s what I found to deal with this time-travel issue.

> **Update (2026-12-20):** A few days ago `git clone` simply hung on me again. Same host, same command, worked fine the week before. Turns out free public proxies attract exactly the kind of people you’d expect, and Daniel pulled the plug on the HTTPS part: *“Due to DOS attacks I have stopped providing the https proxy.”* Fair enough. So I went digging again and found a few more ways: [githubv6.com](https://bitblueten.de/posts/2026-01-24-github-ipv6/#alternative-githubv6com), [more public NAT64 providers](https://bitblueten.de/posts/2026-01-24-github-ipv6/#more-nat64-providers), [Tor](https://bitblueten.de/posts/2026-01-24-github-ipv6/#option-3-tor) and [Cloudflare WARP](https://bitblueten.de/posts/2026-01-24-github-ipv6/#option-4-cloudflare-warp-only-for-github).

## Option 1: The /etc/hosts + proxy hack

The first thing I stumbled upon was a proxy that speaks IPv4 to GitHub on my behalf. [Daniel Winzen](https://danwin.dev/) runs a [public proxy](https://danwin.dev/github-ipv6-proxy/) that exposes GitHub services over IPv6 (thanks a lot for that, by the way).

Because DNS is a suggestion and `/etc/hosts` is the law, I simply overrode GitHub’s hostnames there:

```
2a01:4f8:c010:d56::2 github.com
2a01:4f8:c010:d56::3 api.github.com
2a01:4f8:c010:d56::4 codeload.github.com
2a01:4f8:c010:d56::6 ghcr.io
2a01:4f8:c010:d56::7 pkg.github.com npm.pkg.github.com maven.pkg.github.com nuget.pkg.github.com rubygems.pkg.github.com
2a01:4f8:c010:d56::8 uploads.github.com
2606:50c0:8000::133 objects.githubusercontent.com www.objects.githubusercontent.com release-assets.githubusercontent.com gist.githubusercontent.com repository-images.githubusercontent.com camo.githubusercontent.com private-user-images.githubusercontent.com avatars0.githubusercontent.com avatars1.githubusercontent.com avatars2.githubusercontent.com avatars3.githubusercontent.com cloud.githubusercontent.com desktop.githubusercontent.com support.github.com
2606:50c0:8000::154 support-assets.githubassets.com github.githubassets.com opengraph.githubassets.com github-registry-files.githubusercontent.com github-cloud.githubusercontent.com
```

And that’s it. GitHub works as if nothing ever happened (and still does, as of December 2026).

If you’d rather not touch `/etc/hosts`, you can also use the proxy explicitly.

Via HTTPS (**no longer available**, see the update above):

```
# DEAD – the HTTPS proxy has been shut down
git clone https://danwin1210.de:1443/DanWin/le-chat-php.git
```

or via SSH (still alive at the time of writing):

```
git clone git@github-ipv6-proxy.danwin1210.de:DanWin/le-chat-php.git
```

**Fair warning:** By using the HTTPS approach, you are man-in-the-middle’ing yourself on purpose (SSL is broken in the middle. Do not transfer any sensitive information over this! You’ve been warned!). (Only applied to the HTTPS proxy, which is history now.)

### Alternative: githubv6.com

While I was searching for a replacement, I found another kind soul running a relay: [githubv6.com](https://www.immibis.com/blog/githubv6). This one doesn’t peek into your traffic at all, it just passes packets along like a bored postman (socat, to be precise). TLS and SSH go straight through, so you get GitHub’s real certificate and host key. Nice.

One line in `/etc/hosts`, and my remotes could stay exactly as they were:

```
2a06:7e00:a97:a100::667 github.com
```

That covers `github.com` on ports 80, 443 and 22, so `clone`, `push` and `pull` work over HTTPS and SSH. Everything else (`api.github.com`, `codeload.github.com`, …) isn’t covered, though. And the operator himself has no idea whether GitHub will block it at some point… so same rule as above: it’s a free service run by one person, be nice.

## Option 2: NAT64 / DNS64

In short: your IPv6-only machine asks for a AAAA record, the DNS64 server makes one up based on the IPv4 address, and NAT64 magically translates your IPv6 packets into IPv4 on the fly.

It’s like sending a letter in Elvish and having a goblin deliver it in Klingon. Somehow, the message still arrives, but only if the magical translator is awake and caffeinated. Not every network has this wizardry, but when it works, you can reach IPv4-only services without messing with `/etc/hosts`.

My network doesn’t do this (and I didn’t feel like building it myself), so I went with a public service: [nat64.net](https://nat64.net/).

The easy way is to throw their nameservers straight into your `/etc/resolv.conf`. But then every single DNS query of yours goes through their servers, and I wasn’t too keen on that.

So I grabbed the first DNS server from their website (at the time of writing, it’s `2a01:4f8:c2c:123f::1`) and used the magic of `/etc/hosts` once again: ask their server for the made-up AAAA record for GitHub and append it to the config with a quick one-liner:

```
dig +short github.com AAAA @2a01:4f8:c2c:123f::1 | sed -e 's/$/ github.com/g' >> /etc/hosts
```

Done. `github.com` behaves as normal.

### More NAT64 providers

Goblins occasionally take a day off, too. Luckily nat64.net isn’t the only one: [nat64.xyz](https://nat64.xyz/) keeps a list of public NAT64/DNS64 services (with a status page that shows how reliable each provider has been). If one is down, just switch to the next.

## Option 3: Tor

At some point I thought: if I can’t go around GitHub, I’ll just go through three random strangers’ computers instead. Tor only needs IPv6 to reach its relays, and the exit relay then talks IPv4 to GitHub for me.

So: install Tor and tell it to stick to IPv6 (`/etc/tor/torrc`):

```bash
apt install tor
systemctl restart tor
```

```
ClientUseIPv4 0
ClientUseIPv6 1
ClientPreferIPv6ORPort 1
```

For HTTPS, git gets pointed at the SOCKS port. It has to be `socks5h`, so name resolution happens inside Tor as well (there are no A records for us anyway):

```bash
git config --global http.https://github.com/.proxy socks5h://127.0.0.1:9050
git clone https://github.com/DanWin/le-chat-php.git
```

For SSH, this goes into `~/.ssh/config` (needs `netcat-openbsd`):

```
Host github.com
    ProxyCommand nc -X 5 -x 127.0.0.1:9050 %h %p
```

For a quick one-off, `torsocks git clone ...` does the job, too.

It’s noticeably slower, and GitHub sometimes greets Tor exits with rate limits or a CAPTCHA in the web UI. For plain git operations it worked well enough for me, though.

## Option 4: Cloudflare WARP, only for GitHub

Cloudflare will happily lend you some IPv4 for free. I just wanted to make sure it only gets the GitHub traffic and not my whole life.

WARP is plain WireGuard under the hood, and [wgcf](https://github.com/ViRb3/wgcf) turns it into a normal `wg-quick` config. `wgcf register && wgcf generate` work fine on the IPv6-only host. The only catch: wgcf itself lives on… GitHub. So I downloaded the binary on my laptop and `scp`’d it over.

Then I turned `wgcf-profile.conf` into `/etc/wireguard/warp.conf`:

```ini
[Interface]
PrivateKey = <from wgcf-profile.conf>
Address = 172.16.0.2/32
MTU = 1280
Table = off
PostUp = /usr/local/sbin/warp-github-routes %i

[Peer]
PublicKey = <from wgcf-profile.conf>
AllowedIPs = 0.0.0.0/0
Endpoint = [<IPv6 of engage.cloudflareclient.com>]:2408
```

No IPv6 address, no `::/0`, no `DNS =` line: my IPv6 stays exactly where it is. Because of `Table = off`, wg-quick doesn’t add any routes at all. That’s the job of a small script, which reads GitHub’s own list of networks from `api.github.com/meta` and routes only those through the tunnel. On the very first run there’s no route to the API yet, so it briefly sends all IPv4 through WARP (harmless on an IPv6-only host, there is no other IPv4 anyway).

Did I need a systemd timer for this? No. Did I build one anyway? Obviously. GitHub moves its furniture now and then, so the list gets refreshed once a day.

`/usr/local/sbin/warp-github-routes`:

```sh
#!/bin/sh
# warp-github-routes – route only GitHub's IPv4 ranges through Cloudflare WARP
#
# Usage: warp-github-routes [interface]   (default: warp)
#
# Fetches https://api.github.com/meta, extracts the IPv4 prefixes of the
# configured keys and syncs them as routes on the WARP interface.
# Routes managed by this script are tagged with "proto 250", so other
# routes on the interface are left alone.
set -eu
export LC_ALL=C

IFACE="${1:-${IFACE:-warp}}"
KEYS="${KEYS:-web api git}"
STATE_DIR="${STATE_DIR:-/var/lib/warp-github}"
CACHE="$STATE_DIR/prefixes"
PROTO=250

ip link show dev "$IFACE" >/dev/null 2>&1 || {
    echo "interface $IFACE does not exist" >&2
    exit 1
}

mkdir -p "$STATE_DIR"
tmp=$(mktemp -d)
cleanup() {
    # remove the temporary bootstrap route, if it is still there
    ip -4 route del default dev "$IFACE" proto "$PROTO" 2>/dev/null || true
    rm -rf "$tmp"
}
trap cleanup EXIT

fetch() {
    curl -fsS --max-time 30 -H 'Accept: application/vnd.github+json' \
        -o "$tmp/meta.json" https://api.github.com/meta
}

# First try with the routes we already have. If that fails (first run,
# or api.github.com moved), temporarily send all IPv4 through WARP.
# On an IPv6-only host that's harmless: there is no other IPv4 route.
if ! fetch; then
    ip -4 route replace default dev "$IFACE" proto "$PROTO"
    fetch || echo "could not fetch GitHub meta, using cached list" >&2
fi

if [ -s "$tmp/meta.json" ] &&
    jq -r --arg keys "$KEYS" '
        ($keys | split(" ")) as $k
        | [ $k[] as $x | (.[$x] // [])[] ]
        | map(select(contains(":") | not))
        | unique[]' "$tmp/meta.json" >"$tmp/new" &&
    [ -s "$tmp/new" ]; then
    cp "$tmp/new" "$CACHE.tmp" && mv "$CACHE.tmp" "$CACHE"
fi

[ -s "$CACHE" ] || {
    echo "no prefix list available" >&2
    exit 1
}

# desired routes (normalize bare addresses to /32)
sed 's#^\([0-9.]*\)$#\1/32#' "$CACHE" | sort -u >"$tmp/want"

# current routes ("ip route" prints /32 without suffix and 0/0 as "default")
ip -4 route show dev "$IFACE" proto "$PROTO" |
    awk '{ p = $1
       if (p == "default") p = "0.0.0.0/0"
       else if (p !~ /\//) p = p "/32"
       print p }' |
    sort -u >"$tmp/have"

comm -13 "$tmp/have" "$tmp/want" | while read -r p; do
    ip -4 route replace "$p" dev "$IFACE" proto "$PROTO"
done
comm -23 "$tmp/have" "$tmp/want" | while read -r p; do
    ip -4 route del "$p" dev "$IFACE" proto "$PROTO"
done

echo "$IFACE: $(wc -l <"$tmp/want") GitHub prefixes routed via WARP"
```

`/etc/systemd/system/warp-github-routes@.service`:

```ini
[Unit]
Description=Sync GitHub IPv4 routes via Cloudflare WARP (%i)
Requires=wg-quick@%i.service
After=wg-quick@%i.service network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/warp-github-routes %i
StateDirectory=warp-github
CapabilityBoundingSet=CAP_NET_ADMIN
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
RestrictAddressFamilies=AF_INET AF_INET6 AF_NETLINK AF_UNIX
```

`/etc/systemd/system/warp-github-routes@.timer`:

```ini
[Unit]
Description=Daily refresh of GitHub IPv4 routes via Cloudflare WARP (%i)

[Timer]
OnCalendar=daily
RandomizedDelaySec=1h
Persistent=true

[Install]
WantedBy=timers.target
```

Wire it all up:

```bash
apt install wireguard-tools curl jq
chmod +x /usr/local/sbin/warp-github-routes
systemctl daemon-reload
systemctl enable --now wg-quick@warp warp-github-routes@warp.timer
git clone https://github.com/DanWin/le-chat-php.git
```

And `git clone` finally does what it’s supposed to do.

(Too much effort? Drop `Table = off` and the `PostUp` line, and wg-quick sends *all* IPv4 through WARP. On an IPv6-only host that’s still only the stuff you couldn’t reach anyway.)

As for me: these days GitHub gets the githubv6.com line in `/etc/hosts`, and that’s it. Most of my stuff lives on [Codeberg](https://codeberg.org/) anyway… and they’ve had IPv6 all along.
