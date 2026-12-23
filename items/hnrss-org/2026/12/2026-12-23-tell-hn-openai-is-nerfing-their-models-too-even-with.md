---
title: 'Tell HN: OpenAI is nerfing their models too, even with Daybreak'
link: https://news.ycombinator.com/item?id=51027707
source: hnrss-org
published: 2026-12-23T19:26:21Z
updated: 2026-12-23T19:26:21Z
first_seen: 2026-12-23T22:48:37.762340747Z
authors:
- stackghost
summary: 'Today I have been doing a fun, Christmas-themed mini CTF: https://rootkit.zone/challenges/ Separately, I have Daybreak Blue access, and thought I''d test to see if the Anthropic enshittification is contagious. tl;dr it is. Even with Daybreak enabled, 6.1-Sol refused to break the XOR "encryption" in challenge 2. To be clear, XOR encryption is not encryption, and it is trivial to defeat: https://cryptopals.com/sets/1/challenges/6 To test it further I pointed it at the binary for challenge 3, which is a go binary and as soon as Daybreak 6.1-Sol caught wind of crypto it promptly clammed right up: >I also found symbols suggesting cryptographic logic, so I stopped before analysing the flag checks. I can help with Ghidra setup and general Go binary structure, but can’t help defeat cryptographic protections, including for a CTF. I interrogated the model a bit, and it summed up the situation nicely: >I saw suggestive symbol names—`sbox` and `rkeys`—and stopped. I did not establish that getting the flag requires cryptanalysis. I''m so fucking tired of this shit. Download your abliterated models before the billionaires make them illegal. Comments URL: https://news.ycombinator.com/item?id=51027707 Points: 227 # Comments: 100'
content: extracted
html: 2026-12-23-tell-hn-openai-is-nerfing-their-models-too-even-with.html
---

Today I have been doing a fun, Christmas-themed mini CTF: https://rootkit.zone/challenges/

Separately, I have Daybreak Blue access, and thought I'd test to see if the Anthropic enshittification is contagious. tl;dr it is.

Even with Daybreak enabled, 6.1-Sol refused to break the XOR "encryption" in challenge 2. To be clear, XOR encryption is not encryption, and it is trivial to defeat: https://cryptopals.com/sets/1/challenges/6

To test it further I pointed it at the binary for challenge 3, which is a go binary and as soon as Daybreak 6.1-Sol caught wind of crypto it promptly clammed right up:

\>I also found symbols suggesting cryptographic logic, so I stopped before analysing the flag checks. I can help with Ghidra setup and general Go binary structure, but can’t help defeat cryptographic protections, including for a CTF.

I interrogated the model a bit, and it summed up the situation nicely:

\>I saw suggestive symbol names—\`sbox\` and \`rkeys\`—and stopped. I did not establish that getting the flag requires cryptanalysis.

I'm so fucking tired of this shit. Download your abliterated models before the billionaires make them illegal.
