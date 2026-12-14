---
title: Opus and Sonnet keep breaking written rules in skills
link: https://ajaychavda.com/blog/turn-off-superpowers-frontier-models
source: hnrss-org
published: 2026-12-13T03:53:26Z
updated: 2026-12-13T03:53:26Z
first_seen: 2026-12-14T05:33:32.626430465Z
authors:
- romania1
content: extracted
html: 2026-12-13-opus-and-sonnet-keep-breaking-written-rules-in-skills.html
---

If your coding agent runs a frontier model, uninstall [Superpowers](https://github.com/obra/superpowers) or other skills and keep only the checks that test the result.

[Randal Olson ran 42 real issues through Codex with three models, each with and without the plugin](https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent/). Thirty came from the hard split of Longtail-SWE and twelve from SWE-bench-Live. With Superpowers, Sol solved 54.8% of them instead of 65.5%, and its median cost per issue rose from $0.75 to $2.19. Terra slipped from 56.0% to 53.6%. Only Luna, the weakest of the three, did better, going from 27.4% to 34.5%. Median runtime and cost rose for all three models.

Olson suspects the plugin spends effort telling a strong model "how to do something" it can already work out.

## My own logs agree

I build Hatamoto with /pipeline, a set of agent skills much like Superpowers, plus shell scripts. Since 26 October a small extension has logged every tool call it blocked, and the count reached 3,787 by 13 December.

Each block was a model breaking a rule already written in the skill text, for example a reviewer trying to edit code when reviewers are read-only, or the orchestrator pushing a branch it was told to hand to a gate runner. ***Opus and Sonnet broke our written process rules thousands of times in seven weeks.***

The scripts is much better. The ship gate decides by exit code: tests green, a review file present, zero open P0 or P1 findings, screenshots that match the agreed mockup. It approved 869 runs for shipping with no person signing off.

On a smaller model like Luna, Olson's numbers favour keeping Superpowers installed.

I have not run his benchmark against /pipeline yet, and his test covers fixing one issue at a time, which is narrower than shipping a feature to production. His [benchmark repository](https://github.com/rhiever/superpowers-benchmark) includes the scripts to rerun the comparison with your own skills.
