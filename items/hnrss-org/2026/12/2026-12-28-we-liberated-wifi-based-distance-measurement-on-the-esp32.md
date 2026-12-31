---
title: We liberated WiFi-based distance measurement on the ESP32-C3 [video]
link: https://media.ccc.de/v/40c3-2680-how-we-liberated-wifi-based-distance-measurement-on-proprietary-hardware-esp32-c3
source: hnrss-org
published: 2026-12-28T22:04:32Z
updated: 2026-12-28T22:04:32Z
first_seen: 2026-12-31T09:15:03.140523758Z
authors:
- dverlaeckt80
content: extracted
html: 2026-12-28-we-liberated-wifi-based-distance-measurement-on-the-esp32.html
remote_preview:
  url: https://static.media.ccc.de/media/congress/2026/2680-bd766428-0b8b-542d-a581-7989e93b14f9_preview.jpg
  alt: How we liberated WiFi-based distance measurement on proprietary hardware (ESP32-C3)
---

The ESP32-C3 has an undocumented hardware feature that can timestamp outgoing and incoming WiFi packets with an accuracy of about 1.5 nanoseconds, meant for time-of-flight distance measurement. In Espressif's official library, this feature is not exposed to application developers - it's only used internally to implement WiFi FTM, which is a distance measurement protocol standardized in IEEE802.11mc. Because FTM has a few limitations and caveats that hinder its use in real projects, we created a third-party library that exposes this feature directly to application developers. This allows experimenting with and implementing custom protocols based on timestamps.

WIFI MANUFACTURERS HATE THIS TRICK! TOP 10 SECRET CAPABILITIES OF YOUR CHEAP WIFI CHIP - NUMBER 9 WILL SHOCK YOU!

Okay, we lied: we'll actually talk about only one secret capability of your cheap wifi chip - specifically timestamping WiFi packets with somewhere around 1.5 nanosecond accuracy.

But why should anybody care? Maybe you knew that you can measure physical distances by measuring the time-of-flight of a radio wave. For example, that's how laser measuring tapes work. But, because the speed of light is rather fast \[citation needed\], you need to measure the time of flight very precisely: if your measurement is off by 1 nanosecond, the result will be off by 30cm.

In theory, distance measurement is possible on cheap WiFi chips: The standard IEEE802.11mc defines a time-of-flight-based distance measurement protocol called FTM, and many WiFi chips implement this standard. However, FTM is very inflexible and severely limited in multiple ways, so it's not really used in practice. If you want more flexibility, you need special hardware like SDRs (software-defined radios), which are quite costly (hundreds of euros) and definitely not suited for integration in some hobby project.

Our goal was to get the timestamping flexibility of SDRs with the cheapness of ordinary WiFi chips. Specifically, we looked at the ESP32-C3: that's a popular microcontroller / SoC among hobbyists. It has some nice features, including FTM, and it really is very cheap: about 1€ for just the chip and about 6€ for a small development board. While analyzing the ESP32-C3, we found that closed-source parts of the ESP32-C3's library uses an undocumented hardware feature for timestamping that's not exposed to application developers.

In this talk, we take you on a journey about how we discovered this feature, how we access it outside of the official library, how we used it to enable packet timestamping in custom protocols, and how we built a proof-of-concept protocol that improves upon FTM in flexibility, security, and precision.

This talk hands the building blocks to the audience - for example, you could create an indoor navigation system, or build proximity-based access control like keyless cars, or improve your home automation - and we're sure that the community (maybe you?) has many more creative ideas how precise timestamps can be used.

tl;dr: We expose an undocumented hardware feature that allows timestamping WiFi packets precisely enough to measure physical distance with reasonable accuracy.

Licensed to the public under [http://creativecommons.org/licenses/by/4.0](http://creativecommons.org/licenses/by/4.0)
