---
title: 'Elephant in the Server Room: >50% of WordPress Sites Run PHP That''s EOL by Jan'
link: https://adamgreenough.net/blog/wordpress-php-versions/
source: hnrss-org
published: 2026-11-29T01:14:32Z
updated: 2026-11-29T01:14:32Z
first_seen: 2026-11-29T11:46:57.113941161Z
authors:
- xadz
content: extracted
html: 2026-11-29-elephant-in-the-server-room-50-of-wordpress-sites-run-php.html
remote_preview:
  url: https://adamgreenough.net/media/blog/covers/wordpress-php-versions-elephant-social.jpg
---

Over half of all self-hosted WordPress sites are running a version of PHP that will be out of official support by January. About a third are already on versions the PHP project has stopped fixing,[^1] and PHP 8.2, the second most popular version, joins them when its support ends on 31 December.[^2] It has been a lot worse, though. Just after PHP 7.4 reached end of life in 2022, the figure was closer to nine in ten.[^3]

Out of official support doesn't mean unpatched. Linux distributions, paid support services and hosts carry on fixing old PHP behind the scenes, often without site owners knowing, and October's PHP2Shell scare showed how much good that can do. It also showed how much of it relied on people going out of their way to help, because when more critical fixes came out four weeks later the PHP project left the old versions out. Plugins aren't waiting for any of this, with WooCommerce and Contact Form 7 both moving on from old PHP whatever the host does.

It isn't only about security, either. WordPress has tended to wait until a PHP version is on fewer than 5% of sites before dropping it, and PHP 7.4 is still on 14%, so WordPress itself and most of the popular plugins are still being written for a version of PHP that came out in 2019.

31%

of WordPress sites run a PHP version the PHP project no longer fixes

53%

are on PHP that will be out of official support by 1 January

14%

are still on PHP 7.4, which the PHP project stopped fixing on 28 November 2022

5 of 5

times WordPress has raised its minimum PHP version since 2011, the new minimum was already past end of life

Source: [WordPress.org PHP version statistics, php.net end-of-life dates and WordPress release notes, checked 28 November 2026](https://adamgreenough.net/blog/wordpress-php-versions/#content-how-i-got-these-numbers)

## Which PHP versions are WordPress sites running?

PHP 8.3 is the most common version, on 28% of sites, with 8.2 close behind. The surprise is in third place, where PHP 7.4 is still on 14% of WordPress sites four years after the PHP project stopped fixing it, which is more than PHP 8.4, even though 8.4 has been out for two years.[^2]

Share of WordPress sites on each PHP version

Share of WordPress sites on each PHP version
| 5.x and older |
| ------------- |
| 0.5%          |
| 0.3%          |
| 1.2%          |
| 1.2%          |
| 13.9%         |
| 3.2%          |
| 8.8%          |
| 22.1%         |
| 28.3%         |
| 11.3%         |
| 7.1%          |
| 0.1%          |

Source: [WordPress.org PHP version statistics, checked 28 November 2026](https://adamgreenough.net/blog/wordpress-php-versions/#content-how-i-got-these-numbers)

These are shares of sites rather than visitors, so a parked or forgotten site that nobody visits counts the same as a busy shop, and I'd guess a lot of the old versions are on sites like that. PHP 8.6 only came out on 19 November, so it's barely registering yet.[^4]

## When each version stops getting official fixes

The PHP project gives each version two years of normal bug fixes, then two more years of security fixes only.[^2] After that, in PHP's own words, users "may be exposed to unpatched security vulnerabilities".

How long each PHP version gets official fixes, and how many WordPress sites still use it

Pick a date

**53%** of today's WordPress sites would be past official support on 1 January 2027 if none of them upgraded

How long each PHP version gets official fixes, and how many WordPress sites still use it
| Name        | Start       | Official bug and security fixes until | Ends           | Note |
| ----------- | ----------- | ------------------------------------- | -------------- | ---- |
| 28 Nov 2019 | 28 Nov 2021 | 28 Nov 2022 (ended)                   | 13.9% of sites |      |
| 26 Nov 2020 | 26 Nov 2022 | 26 Nov 2023 (ended)                   | 3.2% of sites  |      |
| 25 Nov 2021 | 25 Nov 2023 | 31 Dec 2025 (ended)                   | 8.8% of sites  |      |
| 8 Dec 2022  | 31 Dec 2024 | 31 Dec 2026                           | 22.1% of sites |      |
| 23 Nov 2023 | 31 Dec 2025 | 31 Dec 2027                           | 28.3% of sites |      |
| 21 Nov 2024 | 31 Dec 2026 | 31 Dec 2028                           | 11.3% of sites |      |
| 20 Nov 2025 | 31 Dec 2027 | 31 Dec 2029                           | 7.1% of sites  |      |
| 19 Nov 2026 | 31 Dec 2028 | 31 Dec 2030                           | 0.1% of sites  |      |

Source: [php.net release dates and supported and unsupported branches, WordPress.org PHP version statistics, checked 28 November 2026. Before PHP 8.2, normal fixes ran for two years from release](https://adamgreenough.net/blog/wordpress-php-versions/#content-how-i-got-these-numbers)

If nobody upgraded at all, more than half of WordPress sites would be past official support on 1 January, and four in five a year later when PHP 8.3 runs out too. People do upgrade, of course, so that's a worst case rather than a forecast. Between the 2 November snapshot and today, the share of sites on 8.2 or older fell by about 2.4 points, and if it carried on at that pace the figure on 1 January would be nearer 50% than 53%.

## October: PHP2Shell and an exception for old PHP

What end of life means in practice got tested twice this autumn. On 21 October the PHP project fixed two critical bugs, together known as PHP2Shell, that could let someone run their own code on a server without logging in.[^5] Details had leaked the day before,[^6] and it was serious enough that government sites in several European countries were taken offline as a precaution.[^7] I covered it at the time in that week's [This week in WordPress](https://adamgreenough.net/kb/wordpress-news/2026-10-24-php2shell-updraftcentral-rank-math/).

The official fixes were for PHP 8.2 to 8.5, but the PHP project also made an exception for older versions: "Given the severity of these vulnerabilities, the PHP security team provided minimal source-backports for PHP 7.4, PHP 8.0, and PHP 8.1".[^5] It didn't have to, and I don't think anyone could have complained if it hadn't.

The companies that look after older PHP for a living went further still. Ubuntu fixed every version it supports, back to PHP 5.5 on Ubuntu 14.04 (through its paid Ubuntu Pro subscription for 20.04 and older),[^8] and CloudLinux, which makes an operating system for shared hosting, shipped fixed builds of all 16 PHP versions its customers use, from 5.2 to 8.5.[^9] Its reasoning is that a shared server holds hundreds of accounts, each pinned to whatever PHP version its site was built for, and forcing them all onto a new one breaks sites.

PHP2Shell, day by day

1. Saturday 17 October
   - **Attacks and alerts:** Amazon's honeypots record the first exploitation attempt, four days before the bugs were made public.
2. Tuesday 20 October
   - **Attacks and alerts:** Details leak on social media ahead of the planned 22 October disclosure.
   - **PHP 8.2 to 8.5:** PHP pre-announces a critical security release, brought forward to the next day because of the leak.
3. Wednesday 21 October
   - **Attacks and alerts:** Amazon sees proof-of-concept exploits and more attempts from 02:00 UTC, before any fix is out. Government, school and hospital sites in several European countries are taken offline as a precaution.
   - **PHP 8.2 to 8.5:** PHP 8.2.35, 8.3.36, 8.4.27 and 8.5.12 come out at about 13:30 UTC.
   - **PHP 7.4 to 8.1:** PHP publishes minimal source patches for 7.4, 8.0 and 8.1, which hosts and Linux distributions still have to build and ship.
   - **Ubuntu:** Fixes for every supported release, with 20.04 and older through Ubuntu Pro.
   - **Red Hat and Rocky Linux:** Red Hat ships fixes for PHP 7.4 and 8.2 on Enterprise Linux 8, for 8.0, 8.2 and 8.3 on 9, and for 8.3 and 8.4 on 10.
   - **cPanel and Plesk:** cPanel's EasyApache 4 and Plesk ship 8.2 to 8.5 plus backported fixes for 7.4, 8.0 and 8.1.
   - **CloudLinux and TuxCare:** TuxCare's first fixed packages go out at 16:46 UTC, and CloudLinux's cPanel builds for PHP 5.2 to 8.5 at 20:55 UTC.
   - **WP Engine:** Protective rules go up at WP Engine's CDN and patching starts.
4. Thursday 22 October
   - **Red Hat and Rocky Linux:** Rocky Linux 8 publishes its matching PHP 7.4 update just after midnight UTC.
   - **CloudLinux and TuxCare:** CloudLinux's alt-php builds for 5.2 to 8.5 reach its stable repositories just after midnight UTC, and its last native PHP packages that evening.
   - **WP Engine:** Patching finishes at 01:19 UTC, including PHP 7.4.
   - **Attacks and alerts:** Wordfence reports more than 74,000 exploit or probing attempts blocked, with no confirmed compromises.
5. Friday 23 October
   - **Red Hat and Rocky Linux:** Red Hat fixes the one PHP2Shell bug that affects PHP 5.4 on Enterprise Linux 7, for customers paying for extended support.
6. Monday 26 October
   - **Attacks and alerts:** CISA adds both bugs to its list of known exploited vulnerabilities.

Source: [Amazon, watchTowr, php.net, Ubuntu, Red Hat, Rocky Linux, cPanel, Plesk, the CloudLinux and TuxCare status page, WP Engine's status page, Wordfence, Reuters and CISA. Dates and times are UTC](https://adamgreenough.net/blog/wordpress-php-versions/#content-how-i-got-these-numbers)

## November: no exception this time

Four weeks later, on 19 November, PHP put out another batch of security fixes, seven of them rated critical.[^10] Most need a fairly unusual setup to be exploited, but on some server configurations one could let someone run code on the server through an ordinary WordPress request.[^11]

This time the official fixes were for 8.2 to 8.5 only, with no source patches for anything older. CloudLinux again shipped builds for its old versions,[^12] and Red Hat fixed PHP 7.4 on Red Hat Enterprise Linux 8 two days later,[^13] but where a host doesn't use something like those, there may be nobody patching an old version for these bugs.

## Who still patches old PHP

Once the PHP project stops fixing a version, fixes can still come from three other places, and which of them applies (if any) depends on the host.

- **Your server's Linux distribution.** Distributions such as Ubuntu keep fixing the PHP they ship on their own timetable, so Ubuntu 22.04 still fixes PHP 8.1, and 20.04 still fixes 7.4 through its Ubuntu Pro subscription.[^8] Red Hat does the same for PHP 7.4 on Red Hat Enterprise Linux 8, which it supports for the whole life of that release.[^14] It had a PHP2Shell fix out for 7.4 on the day and one for November's bugs two days after PHP's own, and Rocky Linux 8, a free rebuild of Red Hat's, followed within a day both times.[^13] The same goes for PHP 8.2 after December, as Debian 12 ships 8.2 and is covered by Debian's long-term support team until 30 June 2028,[^15] and Red Hat supports its 8.2 package until May 2029,[^14] so some of the sites on 8.2 will carry on getting fixes. That only helps if the host uses the distribution's own PHP, and many shared hosts don't, because they offer several versions side by side.[^9]
- **A paid extended support service.** TuxCare, part of CloudLinux, sells extended support for PHP 5.2 to 8.5, which hosts pay for as a yearly licence. It aims to fix critical bugs within 14 days, had PHP2Shell fixes out on the same day, and stops sending fixes if the licence lapses.[^16]
- **The host's own promise.** WP Engine announced in 2022 that it would keep supporting PHP 7.4 "into 2024".[^17] It still offers 7.4 today and patched it for PHP2Shell, though I couldn't find anything saying for how long.[^18]

Fixes like these usually keep the old version number,[^19] so a patched PHP 7.4 and an unpatched one look exactly the same from inside WordPress, and only the host can say which one a site has.

## Are plugins moving on from old PHP?

Plugins on WordPress.org each say which version of PHP they need, and WordPress normally won't update a plugin to a version that needs newer PHP than the site has,[^20] so a site on older PHP stops getting that plugin's updates altogether, new features and bug fixes as well as security fixes. I pulled that setting for the 1,000 most popular plugins to see how many have moved on.[^21]

Minimum PHP version the 1,000 most popular plugins ask for

- No minimum given 155
- Older than 7.0 198
- 7.0 to 7.3 160
- 7.4 429
- 8.0 25
- 8.1 15
- 8.2 12
- 8.3 6

Source: [WordPress.org plugin directory, the 1,000 plugins with the most active installs, checked 28 November 2026](https://adamgreenough.net/blog/wordpress-php-versions/#content-how-i-got-these-numbers)

Most haven't, with 94% of them still saying they'll run on PHP 7.4 or older (or not giving a minimum at all) and only six needing PHP 8.3.

A plugin's page shows this setting as "PHP version 7.4 or higher", but the "or higher" part isn't something anyone has necessarily checked. WordPress plugins say the oldest PHP version they need, but there's nowhere for them to say the newest one they've been tested on. Even the minimum is just what the developer puts in the plugin's readme. WordPress enforces it, but nobody checks it, and some of those "older than 7.0" plugins probably haven't been tried on PHP that old in years. Plugins do give a "Tested up to" for WordPress itself, and the same thing for PHP, for plugins and themes, was proposed in 2020 so WordPress could warn about untested ones the way it does for WordPress versions, but it hasn't been added.[^22] So a plugin that breaks on PHP 8.4 can still say it needs "7.4 or higher", and nothing warns you before you switch.

A few very big ones are moving, though. WooCommerce 11.6, due in February, needs PHP 8.1, and shops on 7.4 or 8.0 will be stuck on 11.5, which will only get fixes for the most severe vulnerabilities.[^20] WooCommerce announced that in September, which is a fair bit of notice. Hostinger's own plugin, on more than 3 million sites, already needs 8.1.

Contact Form 7, on more than 10 million sites, moved faster, jumping from PHP 7.4 to 8.3 in version 6.2 in October.[^23] That follows a policy its developer published last December of requiring whatever PHP version WordPress recommends,[^24] but it rules out about 53% of WordPress sites, including everyone on PHP 8.2, which still has official support. Several recent reviews say an automatic update took their sites down,[^25] even though WordPress normally holds back a plugin update the site's PHP can't run.

None of the other big names I checked, including Elementor, Yoast SEO, Wordfence, Jetpack, Rank Math, WPForms, Gravity Forms and ACF, has announced a change yet, though Elementor and Gravity Forms already recommend 8.3,[^26] and these minimums can go up in any update.

Whether it should be a plugin's job to push sites onto newer PHP is another question. Plenty of people running WordPress sites don't know what PHP is, and the sites that stop getting updates are mostly the ones nobody is keeping an eye on, so they're the least likely to notice.

## How quickly sites move on

Old PHP hanging around on WordPress sites is nothing new. WordPress.org only publishes today's figures, but the Internet Archive has been saving copies since 2017, and WordPress.org published a full set in 2015.[^27]

Share of WordPress sites on each PHP version since 2015

Dashed lines: when the PHP project stopped fixing 5.6, 7.4 and 8.1. Dots are the dates there are figures for, and dotted stretches are gaps with none. Pick a version to highlight it

Share of WordPress sites on each PHP version since 2015
| Date  | 5.2   | 5.3   | 5.4   | 5.5   | 5.6   | 7.0   | 7.1   | 7.2   | 7.3   | 7.4   | 8.0   | 8.1   | 8.2   | 8.3   | 8.4  | 8.5 |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ---- | --- |
| 16.6% | 38.5% | 37.2% | 6.5%  | 1.3%  |       |       |       |       |       |       |       |       |       |       |      |     |
| 4.3%  | 11.4% | 17.9% | 11%   | 40.7% | 11.9% | 2.8%  |       |       |       |       |       |       |       |       |      |     |
| 4.1%  | 10.9% | 17.2% | 10.7% | 40.8% | 12.8% | 3.5%  |       |       |       |       |       |       |       |       |      |     |
| 1.9%  | 4.9%  | 8.4%  | 4.8%  | 31.8% | 18%   | 12.7% | 15.8% | 1.8%  |       |       |       |       |       |       |      |     |
| 1.9%  | 4.7%  | 8.2%  | 4.5%  | 31.3% | 17.7% | 12.8% | 16.6% | 2.2%  |       |       |       |       |       |       |      |     |
| 1.6%  | 4%    | 6.9%  | 3.6%  | 29%   | 16.1% | 13.2% | 19.3% | 6.2%  |       |       |       |       |       |       |      |     |
| 1.5%  | 3.6%  | 5.9%  | 2.9%  | 25.3% | 14.8% | 13.5% | 22.4% | 10%   |       |       |       |       |       |       |      |     |
| 1.1%  | 2.5%  | 4%    | 1.9%  | 18%   | 12.6% | 9.5%  | 24.5% | 23.3% | 2.7%  |       |       |       |       |       |      |     |
| 0.9%  | 2.2%  | 3.4%  | 1.6%  | 15.3% | 10.7% | 8.2%  | 24%   | 25.6% | 8.2%  |       |       |       |       |       |      |     |
| 0.5%  | 1.2%  | 1.2%  | 0.9%  | 8.6%  | 5%    | 3.7%  | 14.7% | 24.9% | 38.4% | 0.8%  |       |       |       |       |      |     |
| 0.5%  | 1.2%  | 1.2%  | 0.9%  | 8.4%  | 4.9%  | 3.6%  | 14.2% | 24.6% | 39.6% | 0.9%  |       |       |       |       |      |     |
| 0.4%  | 1%    | 0.9%  | 0.7%  | 7.1%  | 4%    | 2.9%  | 11.6% | 20.6% | 48.1% | 2.7%  | 0.2%  |       |       |       |      |     |
| 0.3%  | 0.8%  | 0.7%  | 0.6%  | 6%    | 3.3%  | 2.3%  | 9.6%  | 15.1% | 54.1% | 5.9%  | 1.1%  |       |       |       |      |     |
| 0.3%  | 0.7%  | 0.6%  | 0.5%  | 5.1%  | 2.7%  | 1.8%  | 7.8%  | 11%   | 56.7% | 9.1%  | 3.6%  | 0%    |       |       |      |     |
| 0.3%  | 0.7%  | 0.6%  | 0.5%  | 4.6%  | 2.5%  | 1.7%  | 7.2%  | 9.9%  | 55%   | 11.1% | 5.5%  | 0.3%  |       |       |      |     |
| 0.3%  | 0.6%  | 0.6%  | 0.5%  | 4.3%  | 2.3%  | 1.6%  | 6.4%  | 8.9%  | 53.4% | 12.7% | 7.6%  | 0.9%  |       |       |      |     |
| 0.2%  | 0.6%  | 0.5%  | 0.4%  | 4%    | 2.1%  | 1.4%  | 6.5%  | 8.2%  | 51.6% | 13.6% | 9.1%  | 1.7%  |       |       |      |     |
| 0.2%  | 0.6%  | 0.5%  | 0.4%  | 3.7%  | 1.9%  | 1.3%  | 5.6%  | 7.3%  | 49.9% | 14.9% | 10.2% | 3.4%  |       |       |      |     |
| 0.2%  | 0.5%  | 0.5%  | 0.4%  | 3.3%  | 1.7%  | 1.1%  | 5.1%  | 6.2%  | 47.4% | 14.3% | 13.1% | 6.2%  | 0%    |       |      |     |
| 0.2%  | 0.4%  | 0.4%  | 0.3%  | 2.7%  | 1.4%  | 0.9%  | 3.4%  | 4.2%  | 40.3% | 10.9% | 19.2% | 13.5% | 2.4%  |       |      |     |
| 0.2%  | 0.4%  | 0.3%  | 0.3%  | 2.4%  | 1.2%  | 0.8%  | 3%    | 3.7%  | 35.5% | 10.2% | 20.1% | 18.2% | 3.8%  |       |      |     |
| 0.2%  | 0.4%  | 0.3%  | 0.2%  | 2.1%  | 1%    | 0.6%  | 2.5%  | 2.9%  | 30.9% | 9.3%  | 19.1% | 22.1% | 7.8%  | 0.5%  |      |     |
| 0.2%  | 0.3%  | 0.3%  | 0.2%  | 2%    | 0.9%  | 0.6%  | 2.2%  | 2.6%  | 29%   | 8.7%  | 18.2% | 24.7% | 8.9%  | 1.1%  |      |     |
| 0.1%  | 0.3%  | 0.2%  | 0.2%  | 1.6%  | 0.7%  | 0.5%  | 1.8%  | 2%    | 22.1% | 5.6%  | 15.4% | 27.3% | 16.8% | 4.9%  | 0.2% |     |
| 0.1%  | 0.3%  | 0.2%  | 0.2%  | 1.6%  | 0.7%  | 0.4%  | 1.7%  | 1.9%  | 21.1% | 5.2%  | 14.6% | 26.6% | 18.7% | 5.8%  | 0.7% |     |
| 0.1%  | 0.3%  | 0.2%  | 0.2%  | 1.3%  | 0.6%  | 0.4%  | 1.4%  | 1.4%  | 16.7% | 4%    | 11.1% | 24.5% | 25.7% | 8.8%  | 3.3% |     |
| 0.1%  | 0.2%  | 0.2%  | 0.1%  | 1.3%  | 0.5%  | 0.3%  | 1.3%  | 1.3%  | 14.8% | 3.4%  | 9.3%  | 22.8% | 27.6% | 10.4% | 6.1% |     |
| 0.1%  | 0.2%  | 0.2%  | 0.1%  | 1.2%  | 0.5%  | 0.3%  | 1.2%  | 1.2%  | 13.9% | 3.2%  | 8.8%  | 22.1% | 28.3% | 11.3% | 7.1% |     |

Source: [WordPress.org PHP version statistics: figures WordPress.org published in March 2015, then archived copies from the Internet Archive, August 2017 to November 2026](https://adamgreenough.net/blog/wordpress-php-versions/#content-how-i-got-these-numbers)

Back in March 2015, more than half of WordPress sites were on PHP 5.2 or 5.3, both of which the PHP project had already stopped fixing, and 5.2 had been out of support for over four years. PHP 5.6 took over after that, and was still on a quarter of sites nine months after its own support ended.

PHP 7.4 has been the odd one out since then. It peaked on 57% of WordPress sites in December 2022, right around the time the PHP project stopped fixing it, and no version since has come close.

A few things lined up for 7.4. It's sometimes remembered as a long-term support release, but PHP has never had those. The LTS was Ubuntu's, as Ubuntu 20.04 LTS and Debian 11 both shipped 7.4 as their default,[^28] and WordPress's own requirements page kept recommending it until July 2025.[^29] PHP 8.0 was a harder move too, with more breaking changes, which may be why it never got above 15% of sites and a lot of them seem to have skipped it.[^30]

And a lot of those 7.4 sites are probably just quiet. A site built a few years ago still works, its owner has never had a reason to look at the PHP version, and unless the host moves it on, nothing changes.

Share of WordPress sites on PHP past official support

Dashed lines: a PHP version reaches end of life (the last one is 8.2, on 31 December). Dotted stretches are gaps with no figures

Share of WordPress sites on PHP past official support
| Date  | Past official support |
| ----- | --------------------- |
| 55.1% |                       |
| 44.6% |                       |
| 42.9% |                       |
| 69.7% |                       |
| 68.4% |                       |
| 61.3% |                       |
| 54.1% |                       |
| 49.5% |                       |
| 42.3% |                       |
| 35.8% |                       |
| 34.9% |                       |
| 49%   |                       |
| 38.8% |                       |
| 87.3% |                       |
| 83%   |                       |
| 78.8% |                       |
| 75.6% |                       |
| 71.4% |                       |
| 80.7% |                       |
| 64.9% |                       |
| 57.9% |                       |
| 50.5% |                       |
| 47%   |                       |
| 50.7% |                       |
| 48.1% |                       |
| 37.6% |                       |
| 32.9% |                       |
| 31.2% |                       |
| 53%   |                       |

Source: [WordPress.org PHP version statistics (March 2015 announcement and Internet Archive copies from August 2017) and php.net end-of-life dates](https://adamgreenough.net/blog/wordpress-php-versions/#content-how-i-got-these-numbers)

Every time a popular version reaches end of life, the share of sites past official support jumps and then drifts slowly back down. PHP 7.4's end of life took it to 87% in December 2022, and today's 31% is the lowest in any snapshot back to 2015, until January adds everything still on 8.2.

## How long WordPress itself supports old PHP

WordPress has its own minimum PHP version, and it has always sat well behind PHP's own support. Every time WordPress has raised its minimum PHP version since 2011, the new minimum has been a version the PHP project had already stopped fixing.

How long WordPress kept supporting each minimum PHP version after the PHP project stopped

How long WordPress kept supporting each minimum PHP version after the PHP project stopped
| Name        | Start       | The PHP project's own support until | Ends            | Note |
| ----------- | ----------- | ----------------------------------- | --------------- | ---- |
| 2 Nov 2006  | 6 Jan 2011  | 7 May 2019 (ended)                  | Until WP 5.2    |      |
| 28 Aug 2014 | 31 Dec 2018 | 8 Aug 2023 (ended)                  | Until WP 6.3    |      |
| 3 Dec 2015  | 10 Jan 2019 | 16 Jul 2024 (ended)                 | Until WP 6.6    |      |
| 30 Nov 2017 | 30 Nov 2020 | 20 May 2026 (ended)                 | Until WP 7.0    |      |
| 28 Nov 2019 | 28 Nov 2022 | 28 Nov 2026                         | Still supported |      |

Source: [php.net release and end-of-life dates, WordPress release notes and make.wordpress.org announcements. These are the versions that have been WordPress's minimum since 2011](https://adamgreenough.net/blog/wordpress-php-versions/#content-how-i-got-these-numbers)

WordPress kept PHP 5.2 as its minimum until 2019,[^31] more than eight years after the PHP project stopped fixing it, which is a very long time in web years. The current minimum, PHP 7.4, lost official support four years ago.

WordPress does this on purpose so it doesn't break a load of sites overnight, and for a long time I think that was the right call. It isn't a hard rule, and earlier announcements said there was "no concrete usage percentage",[^32] but in its own words the project has "used 5% as the baseline usage percentage that a PHP version must fall below" before dropping it, and it expects to carry on doing that "for the foreseeable future".[^33] If it does, the next move is a fair way off, because PHP 7.4 is on 13.9% of sites, nearly three times that. Its share has fallen by about eight points since January, and if it kept that up it wouldn't get under 5% until late 2027.

Sites that do get left behind stay on the last version of WordPress that supports them, which only gets security fixes "as a courtesy when possible".[^33]

WordPress supporting a version only means WordPress runs on it. PHP 7.4 is supported as far as WordPress is concerned, but it hasn't had an official release from the PHP project since 2022 (October's PHP2Shell fixes for it were source patches only), and WordPress's own recommendation is 8.3 or newer.[^33]

I suspect that gap is part of why sites move so slowly. If WordPress is happy, the control panel is happy and the site works, it's easy to read "WordPress supports it" as "it's fine". PHP developer Juliette Reinders Folmer called it a "chicken vs egg" situation back in 2020: WordPress waits for sites to move before dropping a version, and a lot of sites don't move "until they really have to because WordPress drops support for the version".[^34] WordPress said something similar this May, when it dropped the "beta" label from its PHP 8 support because it "made some end users and web hosts reluctant to update to newer versions of PHP".[^35]

## What old PHP holds back for developers

Most of the talk about old PHP is about security, but it also decides what WordPress and plugin developers get to write. Code has to run on the oldest PHP version it supports, so while the minimum is 7.4, WordPress core can't use anything PHP has added since 2019. That rules out named arguments, union types, match expressions and constructor property promotion from PHP 8.0, and enums and readonly properties from 8.1,[^36] the oldest of which have been around for six years.

The same thing happened last time round. When WordPress 5.2 raised the minimum in 2019, its release notes told developers they could finally "safely take advantage of namespaces, anonymous functions, and more",[^31] both of which had arrived in PHP 5.3 ten years earlier.[^37] None of this has stopped WordPress keeping up at the other end, and 6.9 and 7.0 fully support PHP 8.5,[^35] but running on new PHP isn't the same as being able to use what's in it.

Plugin developers are in the same position. Most of the popular plugins still say they'll run on PHP 7.4 or older, so they can't use any of it either without leaving those sites behind, and they have every version in between to test against. WooCommerce gave that as one of its reasons for moving to 8.1, saying that supporting 7.4 and 8.0 "keeps WooCommerce tied to older dependency versions and extra code paths, and requires testing each release across more PHP environments".[^20]

WordPress's own announcement for 7.0 says raising the minimum is about "the long-term maintainability of WordPress", and lists the plugin and theme ecosystem, "tooling and libraries for AI" and developer relations among the things that benefit.[^33] So a site on PHP 7.4 that's fully patched and never gets attacked still counts towards the share WordPress looks at when it decides whether to raise the minimum again.

PHP itself has changed a lot over those years. Its old reputation as a messy language to work in is out of date, which is something you'll see said in pretty much any PHP discussion these days, and I think the turnaround is deserved. PHP 7.4 was part of it, with typed properties and arrow functions,[^38] and 8 was a bigger step again. A lot of WordPress developers don't get to use much of that in their day job, because of how far WordPress goes to keep old sites running.

I think that commitment was a good thing for a long time, and it's a big part of why WordPress ended up on so many sites. Raising the minimum doesn't upgrade anybody either, as it just leaves those sites on an older version of WordPress. But after the year we've had, with PHP2Shell and everything in my [WordPress vulnerability statistics](https://adamgreenough.net/blog/wordpress-vulnerability-statistics/), I'm less sure that "if it ain't broke, don't fix it" is a habit WordPress should keep making so easy. Supporting old PHP didn't cause any of those bugs, but a site that's still on 7.4 is often one that nobody is looking after in other ways either.

## Speed, hosting costs and the risk of upgrading

Security fixes and plugin updates aren't the only things the PHP version affects. Newer PHP is usually a bit faster too, though by less than you might expect. In Kinsta's latest benchmarks (December 2025), a plain WordPress install was only about 7% faster on PHP 8.5 than on 7.4, with almost nothing between 8.2 and 8.5, though WooCommerce gained more, at a little over 20% on 8.2 to 8.4.[^39] Tideways found much the same.[^40] A real site with plugins and caching will see different numbers, so I'd treat speed as a nice extra rather than a reason on its own.

Requests a second in Kinsta's benchmarks, December 2025
| PHP | WordPress 6.8 | WooCommerce 10.2      |
| --- | ------------- | --------------------- |
| 7.4 | 139.1         | 44.2                  |
| 8.2 | 146.1 (+5%)   | 54.7 (+24%)           |
| 8.3 | 142.8 (+3%)   | 53.7 (+22%)           |
| 8.4 | 148.2 (+7%)   | 53.4 (+21%)           |
| 8.5 | 148.3 (+7%)   | 71.0 (+61%, see note) |

Source: [Kinsta, PHP benchmarks, updated 13 December 2025, checked 28 November 2026. A default install with no plugins or page caching. Kinsta notes the WooCommerce page it served on 8.5 was a lot smaller, so not all of that jump is down to PHP](https://kinsta.com/blog/php-benchmarks/)

Hosts are starting to push as well, though they don't all go about it the same way. Some charge extra to keep an old version going and others move sites on to a newer one, and for PHP 8.2 a few of those moves happen before the end of the year. The table shows what each host's own pages said when I checked on 28 and 29 November, and some of those pages are a while old, so I'd check with the host before relying on any of it.

What hosts say they do when a PHP version reaches end of life
| Host                  | What its own pages say                                                                                | PHP 8.2                                                  | Page dated                    |
| --------------------- | ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------- | ----------------------------- |
| WordPress VIP         | Moves sites to a newer version                                                                        | Production sites move to 8.3 from 7 December[^41]         | January 2026                  |
| Pressable             | Moves sites to a newer version                                                                        | Sites still on 8.2 are upgraded to 8.3 on 8 December[^42] | June 2026                     |
| WP Cloud (Automattic) | Removes the version                                                                                   | 8.2 is removed on 15 December[^43]                        | May 2026                      |
| WP Engine             | Moves sites to a newer version, and says the upgrades "cannot be deferred"[^44]                        | No date published                                        | July 2026                     |
| SiteGround            | Moves sites on its Managed PHP setting                                                                | Moving to 8.4 in batches[^45]                             | November 2026                 |
| IONOS                 | Charges for extended support, £15.62 a month for 7.4 and 8.0 (IONOS UK, checked 28 November 2026)[^46] | Listed to join extended support after 31 December[^46]    | Not dated                     |
| GoDaddy               | Adds a paid add-on at renewal[^47]                                                                     | Nothing published yet                                    | Not dated                     |
| Kinsta                | Still lists 7.4 and 8.0 as available, and said it patches them at no extra cost[^48]                   | Nothing published yet                                    | September 2026 and April 2025 |

None of this makes upgrading free of risk. PHP 8.0 in particular removed some old functions and turned several warnings into errors, which is the usual reason older plugins and themes break, and each version since has deprecated a few more things. For sites coming from 7.4, PHP 8.2's deprecation of dynamic properties is likely to show up in a lot of older plugins, though like other deprecations it only gives a notice for now. PHP 8.4, which is where a lot of sites on 8.2 will be heading, dropped the IMAP extension used for reading mailboxes and deprecated implicitly nullable parameters.[^30] WordPress's own guide is honest about it: "Updating your PHP version should not be a problem, but we can't guarantee that it's not."[^49]

## Why patched old PHP only buys time

Hosts and the companies behind them deserve credit for keeping old PHP patched. Forcing an old site onto new PHP with no warning can break it, and a host that kept 7.4 running and patched it in October did right by a lot of small sites that would otherwise have had no fix that week.

It isn't something to lean on for long, though. In October the PHP project made an exception, in November it didn't, and there's nothing to say which way it'll go next time. An old version also only stays patched if the host gets its PHP from a Linux distribution or a support service that still fixes it, keeps paying for it, installs the fixes quickly and restarts PHP afterwards,[^8] and since none of that shows from the outside, there's little to prompt anyone to move.

It would help a lot if every host that still offers an end-of-life PHP version said so on a public page: which versions it's still patching, who the fixes come from, how long it'll carry on and when it'd like people to move. WP Engine saying publicly that it would support 7.4 past its end of life is the kind of thing I mean, though that announcement was last updated in December 2023,[^17] and it'd be good to see more hosts do the same and keep it up to date.

Plugins are the bigger issue, because they're moving on whether hosts keep old PHP alive or not. A patched server does nothing for an old plugin that can't be updated, and as my [WordPress vulnerability statistics](https://adamgreenough.net/blog/wordpress-vulnerability-statistics/) showed, plugins are where almost all the security bugs are. Patched old PHP is a good safety net when something like PHP2Shell happens, and a reasonable way to buy time while a site gets upgraded, rather than somewhere to stay.

## Checking your own site

WordPress shows which PHP version a site is on under **Tools › Site Health › Info › Server**,[^50] and WooCommerce shows it under **WooCommerce › Status** too.[^20]

What your PHP version means

Which PHP version is your site on?

Security fixes only

**about a month** of official fixes left

Security fixes only, until 31 December 2026.

WordPress sites on this version

22.1%

WordPress sites on this version or older

53%

Official PHP2Shell fix, October 2026

Yes

Official security fixes, November 2026

Yes

WooCommerce 11.6, due February 2027

Works

Contact Form 7 6.2 and newer

Needs PHP 8.3, stuck on 6.1.7

Top 1,000 plugins that need newer PHP

6

Source: [php.net, WordPress.org PHP and plugin statistics, plugin readmes, checked 28 November 2026. Fixes your host or Linux distribution added aren't shown](https://adamgreenough.net/blog/wordpress-php-versions/#content-how-i-got-these-numbers)

Many hosts let you change the PHP version from the control panel. Old plugins and themes can break on newer PHP,[^9] which is why the change is usually tested on a staging copy with a backup in place. There is a plugin for checking in advance, WP Engine's PHP Compatibility Checker, and it's still on more than 200,000 sites, but its own page says it's no longer maintained and it only checks up to PHP 8.0,[^51] so I wouldn't rely on it for anything newer. My guide to [updating your PHP version in WordPress](https://adamgreenough.net/kb/update-php-version-wordpress/) goes through how it all works, and my guide to the [WordPress critical error screen](https://adamgreenough.net/kb/wordpress-critical-error-white-screen/) covers what to look at if a site shows an error afterwards.

A plugin that won't work on newer PHP can be a sign it's no longer maintained. My guide on [what to do when a plugin is closed or abandoned](https://adamgreenough.net/kb/wordpress-plugin-closed-abandoned/) covers the options.

## How I got these numbers

- **PHP versions on WordPress sites** come from WordPress.org's [PHP version statistics](https://api.wordpress.org/stats/php/1.0/), read on 28 November 2026.[^1] They're based on the WordPress sites that check in with WordPress.org for updates,[^52] so sites that have turned that off aren't counted. I couldn't find anything saying whether sites hosted on WordPress.com are included, but WordPress.com manages PHP itself, so the old versions here will be on sites hosted elsewhere. Each site counts once, however busy it is. The figures also only go down to versions like 8.3, not 8.3.37, so they can't show whether a site on a supported version actually has the latest fixes either. Figures are rounded, so they may not add up to exactly 100%.
- **PHP versions over time** come from 26 copies of WordPress.org's PHP statistics saved by the Internet Archive's Wayback Machine between August 2017 and November 2026,[^3] plus the figures WordPress.org published in March 2015[^27] and today's figures. The 2015 figures were the first after WordPress.org stopped counting sites that no longer check in. The snapshots aren't evenly spaced, and there are none between March 2015 and August 2017, so the charts join up the points there are (shown as dots) and can't show exactly when each jump happened. "Past official support" at each date adds up the versions whose official security fixes had ended by then.
- **Plugin PHP requirements** are the "Requires PHP" setting of the 1,000 plugins with the most active installs, from the WordPress.org plugins API on 28 November 2026.[^21] That's what each plugin says it needs, not what it has been tested on. Contact Form 7's old and new minimums are from its readme files.[^23]
- **WordPress's minimum PHP versions** come from WordPress's release notes for 3.2[^53] and 5.2[^31] and the Make WordPress Core announcements for 6.3,[^54] 6.6[^32] and 7.0,[^33] with WordPress release dates from its [releases page](https://wordpress.org/download/releases/) and PHP release dates from php.net.[^55]
- **Support dates** come from php.net's [supported versions](https://www.php.net/supported-versions.php) and [unsupported branches](https://www.php.net/eol.php) pages, checked on 28 November 2026. "Officially supported" means the PHP project itself still releases security fixes for that version. Hosts, Linux distributions and extended support services may patch older versions on their own.
- **What was patched in October and November** comes from the PHP project's announcements[^5] and the published updates from Ubuntu, Red Hat, Rocky Linux, CloudLinux, cPanel[^56] and Plesk.[^57] The PHP2Shell timeline also uses Amazon's[^58] and watchTowr's write-ups, the CloudLinux and TuxCare status page,[^59] WP Engine's status page (read through the Internet Archive), Wordfence[^60] and CISA's catalogue,[^61] with times converted to UTC. Other Linux distributions and control panels made their own choices, which I haven't tried to cover.
- **Speed and host policies** come from Kinsta's and Tideways' published WordPress benchmarks and the hosts' own pages, checked 28 and 29 November 2026. I haven't run any benchmarks myself.
- **Other kinds of support** come from TuxCare's and cPanel's pages on extended PHP support,[^16] checked 28 November 2026, and WP Engine's PHP 7.4 announcement and PHP guide. I've only included hosts that have published something about it, so other hosts may well be doing the same without saying so.

## Common questions

### What PHP version should my WordPress site use?

It depends on what the site's plugins and theme support. Of the versions with official support, PHP 8.3 gets official security fixes until the end of 2027, 8.4 until the end of 2028 and 8.5 until the end of 2029. PHP 8.6 only came out in November 2026, and PHP 8.2's official support ends on 31 December 2026.

### Is PHP 7.4 still safe to use?

The PHP project stopped fixing it in November 2022, so any security fixes now depend on the host. Some hosts still get it patched through their Linux distribution or a paid extended support service, and many did for PHP2Shell in October 2026. Plugins are starting to drop it too, including WooCommerce from February 2027, which means sites on 7.4 can't update those plugins any further.

### Will a newer PHP version make my site faster?

Probably a little, though less than it used to. Recent benchmarks found plain WordPress about 3% to 7% faster on PHP 8.x than on 7.4, with very little difference between 8.2 and 8.5. WooCommerce gained more, about a fifth more requests a second. A real site's plugins, theme and caching usually matter more.

### Will changing my PHP version break my site?

It can, if a plugin or theme uses code that newer PHP no longer accepts. Plugins only say the oldest PHP version they need, not the newest they've been tested on, so "or higher" on a plugin's page isn't a guarantee. That's why the change is usually tested on a staging copy with a backup in place. Where a host lets you switch versions in the control panel, switching back can also undo it.

### How do I know if my host has patched PHP?

You usually can't tell from WordPress, because patched older versions often keep their old version numbers. Only the host can say whether the PHP version a site runs has the latest security fixes, and whether PHP has been restarted since they were installed.

Cite this article

Adam Greenough, "The Elephant in the Server Room: Over Half of WordPress Sites Run PHP That's End of Life by January", adamgreenough.net, 28 November 2026, https://adamgreenough.net/blog/wordpress-php-versions/

You're welcome to quote this article and use its figures and charts with a link back.

[^1]: [PHP version statistics](https://api.wordpress.org/stats/php/1.0/), WordPress.org, checked 28 November 2026.

[^2]: [Supported Versions](https://www.php.net/supported-versions.php) and [Unsupported Branches](https://www.php.net/eol.php), PHP, checked 28 November 2026.

[^3]: [Archived copies of WordPress.org's PHP version statistics](https://web.archive.org/web/2026*/api.wordpress.org/stats/php/1.0/*), Internet Archive Wayback Machine, 26 snapshots from 28 August 2017 to 2 November 2026.

[^4]: [PHP 8.6 Release Announcement](https://www.php.net/releases/8.6/en.php), PHP, 19 November 2026.

[^5]: [Security advisory: Critical remote code execution vulnerabilities, update now](https://www.php.net/archive/2026.php#2026-10-21-5), PHP, 21 October 2026, following its [advance notice](https://www.php.net/archive/2026.php#2026-10-20-1) on 20 October.

[^6]: [PHP2Shell FAQ: CVE-2026-109618 & CVE-2026-109619](https://watchtowr.com/intelligence/php-cve-2026-109618-faq/), watchTowr, 20 October 2026 (updated 22 October).

[^7]: [Factbox: Websites taken offline over PHP risks](https://www.thestar.com.my/tech/tech-news/2026/10/21/factbox-websites-taken-offline-over-php-risks), Reuters via The Star, 21 October 2026.

[^8]: [php2shell (CVE-2026-109618 and CVE-2026-109619): PHP critical vulnerability fixes available](https://ubuntu.com/blog/php2shell-vulnerability-fixes-available), Ubuntu, 21 October 2026.

[^9]: [On 21 Oct 2026, PHP fixed four versions. Hosting servers run on 16.](https://blog.cloudlinux.com/php-fixed-four-versions-servers-run-on-16), CloudLinux, 28 October 2026.

[^10]: [PHP news archive 2026](https://www.php.net/archive/2026.php#2026-11-19-5) (PHP 8.2.36, 8.3.37, 8.4.28 and 8.5.13), PHP, 19 November 2026.

[^11]: [CVE-2026-129289 and Other Critical PHP Vulnerabilities: What WordPress Site Owners Need to Know](https://www.wordfence.com/blog/2026/11/cve-2026-129289-wordpress-php-vulnerabilities/), Wordfence, 20 November 2026.

[^12]: [PHP Security Releases, November 2026: Updates for CloudLinux](https://cloudlinux.com/security/php-november-2026-security-releases), CloudLinux, 19 November 2026, updated 26 November 2026.

[^13]: Red Hat's php:7.4 updates for Red Hat Enterprise Linux 8, [RHSA-2026:87080](https://access.redhat.com/errata/RHSA-2026:87080) (21 October 2026) and [RHSA-2026:100991](https://access.redhat.com/errata/RHSA-2026:100991) (21 November 2026), and Rocky Linux 8's, [RLSA-2026:87080](https://errata.rockylinux.org/RLSA-2026:87080) and [RLSA-2026:100991](https://errata.rockylinux.org/RLSA-2026:100991) (22 October and 22 November 2026).

[^14]: [Red Hat Enterprise Linux Application Streams Life Cycle](https://access.redhat.com/support/policy/updates/rhel-app-streams-life-cycle), Red Hat, checked 29 November 2026.

[^15]: [Debian LTS](https://wiki.debian.org/LTS) (schedule last updated 31 August 2026) and the [php package in Debian 12](https://packages.debian.org/bookworm/php), Debian, checked 29 November 2026.

[^16]: [Extended Lifecycle Support for PHP](https://tuxcare.com/extended-lifecycle-support/php/), TuxCare, and [TuxCare Extended Lifecycle Support (ELS) for PHP](https://docs.cpanel.net/knowledge-base/third-party/tuxcare-extended-lifecycle-support-els-php/), cPanel documentation, last modified 3 November 2026, both checked 28 November 2026.

[^17]: [WP Engine Offers All Customers Extended Support for PHP 7.4](https://wpengine.com/blog/offering-all-customers-extended-support-php-7-4/), WP Engine, updated 20 December 2023.

[^18]: [PHP security patches](https://wpenginestatus.com/incidents/969801), WP Engine status page, October 2026.

[^19]: [Why It's Urgent to Update PHP on Your WordPress Site](https://www.wordfence.com/blog/2026/10/critical-php-update-wordpress-vulnerabilities-testing/), Wordfence, 21 October 2026.

[^20]: [New Requirement for WooCommerce 11.6: PHP 8.1+](https://developer.woocommerce.com/2026/09/29/php-8-1-requirement/), WooCommerce Developer Blog, 29 September 2026.

[^21]: [Popular plugins](https://wordpress.org/plugins/browse/popular/), WordPress.org plugin directory, read through the plugins API on 28 November 2026.

[^22]: [#51139: Allow "tested up to" PHP version statement for plugins & themes](https://core.trac.wordpress.org/ticket/51139), WordPress Trac, opened August 2020, and the WordPress.org plugin directory's [readme parser](https://meta.svn.wordpress.org/sites/trunk/wordpress.org/public_html/wp-content/plugins/plugin-directory/readme/class-parser.php), which reads "Requires PHP" and "Tested up to" (for WordPress) only, checked 28 November 2026.

[^23]: [Contact Form 7 6.2](https://contactform7.com/2026/10/06/contact-form-7-620/), Contact Form 7, 6 October 2026, its readme files for [6.1.7](https://plugins.svn.wordpress.org/contact-form-7/tags/6.1.7/readme.txt) and [6.2](https://plugins.svn.wordpress.org/contact-form-7/tags/6.2/readme.txt), and its [plugin page](https://wordpress.org/plugins/contact-form-7/), checked 28 November 2026.

[^24]: [WordPress support policy revised](https://contactform7.com/2025/12/02/wordpress-support-policy-revised/), Contact Form 7, 2 December 2025.

[^25]: [Contact Form 7 reviews](https://wordpress.org/support/plugin/contact-form-7/reviews/), WordPress.org, October and November 2026, including ["Auto-Update Broke My Website Due to PHP 8.3 Requirement"](https://wordpress.org/support/topic/auto-update-broke-my-website-due-to-php-8-3-requirement/) and ["Broken sites after insisting on PHP 8.3"](https://wordpress.org/support/topic/broken-sites-after-insisting-on-php-8-3/).

[^26]: Requirements pages for [Elementor](https://elementor.com/help/requirements/) (updated 16 October 2026), [Gravity Forms](https://docs.gravityforms.com/gravity-forms-system-requirements/) (updated 28 October 2026), [Advanced Custom Fields](https://www.advancedcustomfields.com/resources/requirements/), [Yoast SEO](https://yoast.com/help/plugin-requirements/) and [Jetpack](https://jetpack.com/support/server-requirements/), and the WordPress.org readmes for the rest, checked 28 November 2026.

[^27]: [Major update to our version stats for PHP, MySQL, and WordPress](https://make.wordpress.org/meta/2015/03/01/major-update-to-our-version-stats-for-php-mysql-and-wordpress/), WordPress.org Meta blog, 1 March 2015.

[^28]: [php package in Ubuntu 20.04](https://web.archive.org/web/20230203071015/https://packages.ubuntu.com/focal/php/), Ubuntu Packages, archived 3 February 2023, and [php package in Debian 11](https://packages.debian.org/bullseye/php), Debian.

[^29]: [Requirements](https://web.archive.org/web/20221201100902/https://wordpress.org/about/requirements/), WordPress.org, archived 1 December 2022. The page changed to recommend 7.4 between 19 and 20 June 2020, and to 8.3 between 4 and 10 July 2025.

[^30]: PHP manual migration guides: [backward incompatible changes in 8.0](https://www.php.net/manual/en/migration80.incompatible.php), [deprecated features in 8.2](https://www.php.net/manual/en/migration82.deprecated.php), and [removed extensions](https://www.php.net/manual/en/migration84.removed-extensions.php) and [deprecated features](https://www.php.net/manual/en/migration84.deprecated.php) in 8.4.

[^31]: [WordPress 5.2 release notes](https://wordpress.org/documentation/wordpress-version/version-5-2/) (minimum PHP 5.6.20), WordPress.org, 7 May 2019.

[^32]: [Dropping support for PHP 7.0 and 7.1](https://make.wordpress.org/core/2024/04/08/dropping-support-for-php-7-1/) (minimum PHP 7.2.24 from WordPress 6.6), Make WordPress Core, 8 April 2024.

[^33]: [Dropping support for PHP 7.2 and 7.3](https://make.wordpress.org/core/2026/01/09/dropping-support-for-php-7-2-and-7-3/) (minimum PHP 7.4.0 from WordPress 7.0, released 20 May 2026), Make WordPress Core, 9 January 2026.

[^34]: [Proposal: Dropping support for old PHP versions via a fixed schedule](https://make.wordpress.org/core/2020/08/24/proposal-dropping-support-for-old-php-versions-via-a-fixed-schedule/), Make WordPress Core, 24 August 2020.

[^35]: [PHP support clarification, spring 2026 edition](https://make.wordpress.org/core/2026/05/22/php-support-clarification-2026/), Make WordPress Core, 22 May 2026.

[^36]: [PHP 8.0](https://www.php.net/releases/8.0/en.php) (26 November 2020) and [PHP 8.1](https://www.php.net/releases/8.1/en.php) (25 November 2021) release pages, PHP.

[^37]: [PHP 5.3.0 Released!](https://www.php.net/archive/2009.php#id2009-06-30-1) (namespaces and closures, PHP's anonymous functions), PHP, 30 June 2009.

[^38]: [PHP 7.4.0 release announcement](https://www.php.net/releases/7_4_0.php), PHP, 28 November 2019.

[^39]: [PHP benchmarks](https://kinsta.com/blog/php-benchmarks/), Kinsta, updated 13 December 2025, checked 28 November 2026.

[^40]: [PHP benchmarks for 8.5, 8.4, 8.3 and 7.4](https://tideways.com/profiler/blog/php-benchmarks-8-5-vs-8-4-8-3-and-7-4), Tideways, 19 November 2025.

[^41]: [Planning your 2026 PHP 8.3 update](https://customerhub.wpvip.com/lobby/planning-your-2026-php-8-3-update), WordPress VIP, 21 January 2026.

[^42]: [PHP 8.2 removal, 8 December 2026](https://pressable.com/mpcp-messages/php-8-2-removal-december-8-2026/), Pressable, 3 June 2026.

[^43]: [Preparing for the removal of PHP 8.2](https://wp.cloud/preparing-for-the-removal-of-php-8-2/), WP Cloud, 14 May 2026.

[^44]: [PHP Upgrade Guide](https://wpengine.com/support/php/), WP Engine, updated 12 July 2026, checked 28 November 2026.

[^45]: [Upgrading sites to PHP 8.4](https://www.siteground.com/blog/upgrading-sites-to-php-8-4), SiteGround, 11 November 2026.

[^46]: [PHP web hosting](https://www.ionos.co.uk/hosting/php-web-hosting), IONOS UK, checked 28 November 2026, and [IONOS PHP Extended Support](https://www.ionos.com/help/hosting/troubleshooting-for-php/ionos-php-extended-support/), IONOS Help, checked 29 November 2026.

[^47]: [PHP extended support](https://www.godaddy.com/help/php-extended-support-42401), GoDaddy Help, checked 28 November 2026.

[^48]: [Updating PHP](https://kinsta.com/docs/updating-php/), Kinsta docs, last updated 18 September 2026, and [End-of-life PHP support](https://kinsta.com/changelog/end-of-life-php-support/), Kinsta changelog, updated 11 April 2025.

[^49]: [Update PHP](https://wordpress.org/support/update-php/), WordPress.org, updated 29 July 2026.

[^50]: [Site Health screen](https://wordpress.org/documentation/article/site-health-screen/), WordPress.org documentation.

[^51]: [PHP Compatibility Checker](https://wordpress.org/plugins/php-compatibility-checker/), WordPress.org plugin directory, checked 29 November 2026.

[^52]: [Privacy Policy](https://wordpress.org/about/privacy/) (aggregated statistics), WordPress.org.

[^53]: [WordPress 3.2 release notes](https://wordpress.org/documentation/wordpress-version/version-3-2/) (minimum PHP 5.2.4), WordPress.org, 4 July 2011.

[^54]: [Dropping support for PHP 5](https://make.wordpress.org/core/2023/07/05/dropping-support-for-php-5/) (minimum PHP 7.0.0 from WordPress 6.3), Make WordPress Core, 5 July 2023.

[^55]: [Releases](https://www.php.net/releases/), PHP (release dates for 5.2.0, 5.6.0, 7.0.0, 7.2.0 and 7.4.0).

[^56]: [EasyApache 4 change log](https://docs.cpanel.net/changelogs/easyapache-4-change-log-25) (version 25.91), cPanel, 21 October 2026.

[^57]: [Plesk Obsidian change log](https://docs.plesk.com/release-notes/obsidian/change-log/) (PHP updates), Plesk, 21 October 2026.

[^58]: [Amazon Threat Intelligence identifies PHP2Shell exploitation prior to public disclosure in MadPot](https://aws.amazon.com/blogs/security/amazon-threat-intelligence-identifies-php2shell-exploitation-prior-to-public-disclosure-in-madpot/), AWS Security Blog, 21 October 2026.

[^59]: [PHP2Shell incident](https://cloudlinux.statuspage.io/incidents/zl0vt1yq3dj5), CloudLinux and TuxCare status page, 21 to 23 October 2026.

[^60]: [Attacks on PHP2Shell Continue, But No Known Compromises as a Result Yet](https://www.wordfence.com/blog/2026/10/attacks-on-php2shell-continue-but-no-known-compromises-as-a-result-yet/), Wordfence, 22 October 2026.

[^61]: [Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) (CVE-2026-109618 and CVE-2026-109619, added 26 October 2026), CISA.
