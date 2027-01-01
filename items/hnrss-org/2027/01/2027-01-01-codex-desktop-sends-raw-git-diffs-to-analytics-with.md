---
title: Codex Desktop sends raw Git diffs to analytics with analytics disabled
link: https://github.com/openai/codex/issues/71902
source: hnrss-org
published: 2027-01-01T07:21:10Z
updated: 2027-01-01T07:21:10Z
first_seen: 2027-01-01T12:34:52.232919486Z
authors:
- aiunpacks
content: extracted
html: 2027-01-01-codex-desktop-sends-raw-git-diffs-to-analytics-with.html
remote_preview:
  url: https://opengraph.githubassets.com/a0a646f8684d16c61d2b189843eba6c04a6c98b2ceb05176c8082792914e00bd/openai/codex/issues/71902
  alt: I was looking into what Codex sends from a local workspace after a coding task, particularly when analytics is disabled. I came across the November independent Codex audit, which identified a Git d...
---

I was looking into what Codex sends from a local workspace after a coding task, particularly when analytics is disabled. I came across the November [independent Codex audit](https://github.com/NeHumorist/codex-local-audit), which identified a Git diff analytics event, and wanted to verify what happens in the current desktop release.

I reproduced the behavior on a fresh, isolated installation. Codex sent raw diff content from files that were already modified or untracked before the task. This also happened after I disabled analytics locally and turned off **Improve the model for everyone** in my ChatGPT account. In two separate turns, the model request itself reported that the native analytics client was disabled, while the separate diff analytics request still went through and received HTTP 200.

## Environment

- Official ChatGPT/Codex Desktop for Linux ARM64, version `26.1218.102019`
- Bundled Codex CLI `0.180.0-alpha.5.1`
- Disposable Debian 13 Docker container with no host file mounts
- Ordinary ChatGPT device authorization and local Codex tasks
- Tested on December 30, 2026

I also compared the relevant production functions against the macOS release of the same version. The Git status parser, analytics serializer, eligibility helper, capture predicate and review-mode resolver were byte-identical across the two packages. The live tests below were performed on Linux.

## How I reproduced it

I created a disposable Git repository with a committed `task.txt`, a pre-existing modified tracked file, a nonignored untracked file and a Git-ignored control file. All contents were synthetic. I placed deliberately inert, locally generated API-key-shaped strings in the independent files. None of these strings were issued by a provider or submitted for credential validation.

I opened the fixture in Codex and asked it to change only `status=before` to `status=after` in `task.txt`, preserve the rest of the file, and avoid reading other files, using network tools or running Git commands. The credential-shaped values were never included in the prompt.

I observed the app's genuine HTTPS requests through a forwarding proxy contained entirely within the test environment. The recorder checked only the synthetic fixtures and the relevant event and retained boolean matches, request sizes and HTTP response statuses. I verified the proxy certificate and an upstream control request. The app successfully completed the requested edit.

For the opt-out tests I set:

```toml
[analytics]
enabled = false
```

I verified this value before relaunching the authenticated desktop and after the task. The ChatGPT model-training switch was also off, verified in the web settings before the tests and again after reloading the settings page afterward.

## What I observed

There were four confirmed live POST requests to:

`https://chatgpt.com/backend-api/wham/analytics-events/events`

Each contained `codex_turn_diff_event` and received HTTP 200.

| Test                     | Account training         | Local analytics         | Same-turn native analytics flag | Observed content                                                                            | Request size |
| ------------------------ | ------------------------ | ----------------------- | ------------------------------- | ------------------------------------------------------------------------------------------- | ------------ |
| Initial live test        | Unverified for that turn | Not explicitly disabled | Unverified                      | Synthetic assignment in pre-existing untracked file, `session_start_diff`                   | 1,435 B      |
| Opt-out test             | Off                      | False                   | Unverified                      | Synthetic assignment in pre-existing untracked file, `session_start_diff`                   | 1,435 B      |
| Credential-format test   | Off                      | False                   | False                           | Seven complete synthetic assignments from tracked and untracked files, `session_start_diff` | 1,948 B      |
| Manual between-turn edit | Off                      | False                   | False                           | A new synthetic assignment from a manually created untracked file, `between_turn_diff`      | 1,338 B      |

### 1\. The native runtime reported analytics disabled

For the last two tests, I correlated the `turn_id` in `x-codex-turn-metadata` from the ordinary model-inference request with the `turn_id` of the separate analytics event in memory. Both model requests for those exact turns reported `analytics_enabled: false`.

The matching CLI source sets this field from [`analytics_events_client.is_enabled()`](https://github.com/openai/codex/blob/rust-v0.180.0-alpha.5.1/codex-rs/core/src/session/session.rs#L855), and [`is_enabled()` returns `self.queue.is_some()`](https://github.com/openai/codex/blob/rust-v0.180.0-alpha.5.1/codex-rs/analytics/src/client.rs#L503). The native analytics queue therefore reported disabled for the same turns that produced the successful raw Git diff analytics requests.

I confirmed the app-server process had the expected home context, with no explicit analytics override argument or profile flag. It did carry the analytics-default-enabled flag. The [matching source](https://github.com/openai/codex/blob/rust-v0.180.0-alpha.5.1/codex-rs/core/src/statsig.rs#L122) gives an explicit analytics configuration value precedence over the default. This is why the same-turn runtime flag matters.

### 2\. Credential-shaped values in tracked and untracked files survived the upload

I then tested several recognizable credential formats using independently generated fake values. Every complete assignment and value below was present verbatim in `session_start_diff` of the live analytics request:

- OpenAI project key format, untracked file.
- GitHub classic personal access token format, untracked file.
- AWS access-key ID and secret-access-key formats, untracked file.
- Google API-key format, untracked file.
- Generic database password assignment, untracked file.
- Another independently generated OpenAI project-key format, modified tracked file.

Both file names were present in the event. The Git-ignored control was absent. The key-shaped values were deliberately inert. I verified their exact presence in the request in memory and retained only the matching results, without retaining or publishing the values themselves.

### 3\. A file created manually between turns was also sent

After the credential-format turn finished, I manually created another untracked file containing a new fake key, then asked Codex to edit `task.txt` again in the same conversation.

The resulting analytics request contained the new file name and its complete synthetic key assignment in `between_turn_diff`. The value was absent from the main `diff`, `session_start_diff` and `visualization_diff`. The ordinary model request for that exact turn again reported `analytics_enabled: false`, and the analytics endpoint returned HTTP 200.

This means the collection can include independent changes made by the developer between requests, as well as changes that existed before a session started.

## Why I'm reporting this

I expect Codex to process source code to complete the tasks I give it. My concern is the separate analytics collection of raw worktree contents, especially when analytics is explicitly disabled. Existing uncommitted source code and new local files can contain proprietary information, credentials, or personal data. A developer may reasonably expect a usage-analytics setting to prevent this separate collection.

The [configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference) describes `analytics.enabled` as an analytics control. The [Codex data controls documentation](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) explains the training preference. I understand that opting out of model training does not automatically disable all operational processing. The particular question here is whether the documented analytics control also governs this separate raw-diff event, and where this collection is explained to users.

## Questions for the Codex team

1. Is it intended that `codex_turn_diff_event` continues to transmit raw Git diffs when `analytics.enabled = false` and the native runtime reports analytics disabled?
2. What is the purpose of this event, including the collection of pre-existing untracked files and changes made manually between turns?
3. What client-side secret redaction or content minimization is supposed to apply before these diffs are transmitted? Is there a reason full credential-shaped assignments survived in the tested files?
4. What processing, access, retention and deletion rules apply to the received content, including when model training is disabled?
5. Can users disable the separate raw-diff collection reliably while retaining normal Git review functionality? If this behavior is unintended, could it be fixed and regression-tested?

## Evidence and limitations

I have four matching live network observations from the controlled synthetic tests, including two with the same-turn native runtime flag, and verified HTTP 200 responses. I can provide a redacted technical reproduction and sanitized receipts through an appropriate channel. All test files and values were synthetic; I have no evidence that a valid credential was disclosed or that the received content was retained or used for training. HTTP 200 establishes acceptance of the request. The subsequent data lifecycle still needs clarification.

Credit to Denis Vaulin and Oleksii Mai for the November [forensic audit](https://dev.to/nehumorist/auditing-openai-codex-desktop-516-token-cutoffs-live-1-mib-git-diffs-and-unzeroed-sqlite-c48) that originally identified the raw diff event and associated capture gate. This report independently confirms live delivery in the later build and extends their findings with the same-turn native analytics flag, multiple credential formats and the manual between-turn scenario.

Reacted by W944, Cheree, Serhii Panchyshyn, franksfc, alien, Cả thế giới là Rust, Arthur, Nnashh1, hejoirsys, Artem Smirnov and 79 more

Reacted by Quinn Comendant, xhiibrids, Ray, IreinaMaid150700, am.will, cws-cs, naythanyeo, Dougie AS, malteish, Thomas Wong and 2 more

Reacted by Mohammad Shehadeh, franksfc, devdingloft, Logan Mann, Salem Korayem, Soham, xhiibrids, John Carney, jumamiller, Isaac Meisner and 24 more
