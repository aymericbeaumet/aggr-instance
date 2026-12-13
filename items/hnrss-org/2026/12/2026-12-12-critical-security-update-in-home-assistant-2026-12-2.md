---
title: Critical security update in Home Assistant 2026.12.2
link: https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/
source: hnrss-org
published: 2026-12-12T17:04:55Z
updated: 2026-12-12T17:04:55Z
first_seen: 2026-12-13T14:58:13.990724944Z
authors:
- coryalthoff
summary: 'https://lwn.net/Articles/1113166/ https://blog.trailofbits.com/2026/12/10/unpatched-critical-v... Comments URL: https://news.ycombinator.com/item?id=50867211 Points: 253 # Comments: 164'
content: extracted
html: 2026-12-12-critical-security-update-in-home-assistant-2026-12-2.html
remote_preview:
  url: https://www.home-assistant.io/images/blog/2026-12-critical-security-update-in-home-assistant-2026-12-2/art.webp
  alt: Critical security update in Home Assistant 2026.12.2
---

![Critical security update in Home Assistant 2026.12.2](https://www.home-assistant.io/images/blog/2026-12-critical-security-update-in-home-assistant-2026-12-2/art.webp)

Please update your Home Assistant to 2026.12.2 now to fix critical security vulnerabilities.

There is no evidence the vulnerabilities were exploited in any Home Assistant instance. As with all threats of this severity, we took action immediately, and will continuously monitor and analyze the situation as it moves forward.

On December 10, 2026, security researchers Trail of Bits publicly disclosed critical vulnerabilities in orjson, a Python library Home Assistant uses to handle JSON. We have immediately released version 2026.12.2 to address this.

**Home Assistant OS:** If you don’t see the update yet, go to **Settings** > **⋮** (top right) > **Check for updates**. Home Assistant Core 2026.12.2 will then become available to install. This check also automatically installs Supervisor 2026.12.2.

**Home Assistant Container:** Update your container to version 2026.12.2.

As a precaution, [Nabu Casa has disabled remote access](https://www.nabucasa.com/news/2026-12-10-remote-access-security-update/) through Home Assistant Link (formerly Home Assistant Cloud) for Home Assistant 2026.12.1 and older, and began notifying all Link users by email. Once you are on 2026.12.2, Link works as normal again. We know this is disruptive, especially if you are away from home.

If you are not near your Home Assistant and your remote access is disabled, you can temporarily re-enable it from the [Nabu Casa Account page](https://account.nabucasa.com/). If you do, please start the update right away. For full instructions, see [Nabu Casa’s support documentation](https://support.nabucasa.com/hc/en-us/articles/41353664169757-Reconnect-Home-Assistant-Link-after-remote-access-has-been-disabled).

For more details, you can read Trail of Bits’ security advisory [“Unpatched critical vulnerabilities in orjson,”](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/) which explains they found vulnerabilities that *“… can allow arbitrary code execution when serializing untrusted data and allow attackers to alter what an application reads when parsing untrusted JSON.”*

Once we became aware of these vulnerabilities, developers at the Open Home Foundation immediately started working on updates for all affected projects, including Home Assistant and its Supervisor, as well as Music Assistant and ESPHome. All projects have updates available now that replace orjson with meteorjson, a fork by Trail of Bits that contains the fixes. We want to thank Trail of Bits for their research and for making these fixes available.

If you are also a user of [Music Assistant](https://www.music-assistant.io/blog/2026/12/11/critical-security-update-in-music-assistant-2-10-16/) or [ESPHome](https://esphome.io/blog/2026/12/11/critical-security-update-in-esphome-2026-11-3/), please update those projects as well.
