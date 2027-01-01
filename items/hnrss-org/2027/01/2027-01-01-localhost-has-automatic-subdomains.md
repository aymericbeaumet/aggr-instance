---
title: localhost has automatic subdomains
link: https://charemza.name/blog/posts/development/tips/subdomains-of-localhost/
source: hnrss-org
published: 2027-01-01T12:46:10Z
updated: 2027-01-01T12:46:10Z
first_seen: 2027-01-01T20:25:11.738412999Z
authors:
- michalc
content: extracted
html: 2027-01-01-localhost-has-automatic-subdomains.html
remote_preview:
  url: https://charemza.name/assets/images/michal-charemza.jpeg
  alt: Michal Charemza
---

For years I've been tinkering with /etc/hosts needlessly

Friday January 1st, 2027

Something I only found out recently: `localhost` has automatic subdomains that all resolve to `127.0.0.1`. For example, `anything.localhost`, or you can even go deeper and have `many.nested.subdomains.localhost`.

This is particularly handy for development of non-trivial web apps/sites/services that might involve a few different domains – not only because you don't have to tinker with `/etc/hosts`, but because browsers treat these domains as secure, even without HTTPS. So everything "just works" as it would if accessed over HTTPS.

That is all. Happy New Year! 🎉
