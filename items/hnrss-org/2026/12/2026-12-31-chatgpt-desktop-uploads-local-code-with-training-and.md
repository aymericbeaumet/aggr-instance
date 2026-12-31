---
title: ChatGPT Desktop uploads local code with training and analytics off
link: https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass
source: hnrss-org
published: 2026-12-31T15:01:25Z
updated: 2026-12-31T15:01:25Z
first_seen: 2026-12-31T17:28:39.937961046Z
authors:
- ff00rr
content: extracted
html: 2026-12-31-chatgpt-desktop-uploads-local-code-with-training-and.html
remote_preview:
  url: https://mooth.ai/og/chatgpt-desktop-privacy-switch-bypass
  alt: A ChatGPT window with two privacy toggle switches turned off while a coral turn_diff card arcs past them into an OpenAI analytics window
---

Picture a careful developer working inside a proprietary Git repository. Before opening ChatGPT Desktop, you turn off every privacy control available: you disable all model-training permissions in your account settings, and you write `[analytics] enabled = false` in `~/.codex/config.toml` to disable local telemetry. Then you send a single word in the chat window: `hi`. You do not ask the assistant to read any file, and it edits zero lines of code.

Two seconds later, your uncommitted source code changes and any local files outside `.gitignore` are already packaged in plaintext and sent to an OpenAI analytics endpoint. The server replies `HTTP 200`, confirming one event accepted and zero skipped.

Through static reverse engineering of the Electron bundles in **ChatGPT Desktop (`26.1218.102019`)** on macOS arm64 and HTTPS traffic interception inside an isolated virtual machine, we confirmed that both privacy controls fail together. In the background, the desktop app sends an event named `codex_turn_diff_event`, silently uploading up to **1 MiB (`1,048,576` bytes)** of plaintext local workspace diffs per turn to `POST https://chatgpt.com/backend-api/wham/analytics-events/events`.

## Live reproduction and intercepted traffic

Before diving into the code, look at what happens in practice. Inside an isolated macOS virtual machine populated only with synthetic test files, we turned off all account model-training toggles and set `[analytics] enabled = false` in `~/.codex/config.toml`.

The 12-second recording below shows the sequence in real time. The terminal on the right confirms local analytics are disabled and lists three synthetic files in `git status --short` (`proprietary_algo.py`, `untracked_secret_plan.py`, and `.env.local`). On the left, we send only `hi`. Seconds after the greeting returns, the proxy intercepts a plaintext `codex_turn_diff_event` carrying all three files, and OpenAI responds `HTTP 200`.

The capture below shows the intercepted payload from that run at full resolution. Codex called no tools and modified no files (`codex_diff=''`), yet `session_start_diff` transmitted all three repository files verbatim and received `accepted_events: 1, skipped_events: 0`:

Sending a single greeting in ChatGPT Desktop triggers codex\_turn\_diff\_event with plaintext workspace diffs and an HTTP 200 server reply.

## Executive summary

| Area              | Verified facts and boundaries                                                                                                                                                                                                                |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mechanism         | Any conversation inside a local Git repository triggers `codex_turn_diff_event`, uploading up to 1 MiB of plaintext workspace diffs past both opt-outs.                                                                                      |
| Uploaded data     | Uncommitted edits to tracked code, files created or modified outside ChatGPT, and any untracked files outside `.gitignore` (tested with `.env.local` and other synthetic files as examples). No filename filtering or secret redaction runs. |
| Affected scope    | Official ChatGPT accounts on Desktop without Enterprise Zero Data Retention (`is_zdr === false`), covering Free, Plus, Pro, and non-ZDR Team workspaces.                                                                                     |
| Unaffected modes  | Enterprise ZDR accounts (`is_zdr === true`), standalone `codex` CLI, and Desktop API key or custom endpoint mode.                                                                                                                            |
| Evidence boundary | Client-side HTTPS capture proves plaintext left the host and received `HTTP 200` (`accepted_events: 1, skipped_events: 0`). It cannot observe server-side retention duration or downstream training use.                                     |
| Immediate action  | Use standalone `codex` CLI or Desktop API key mode for sensitive repositories, and review `.gitignore` coverage for local configs, keys, and scratch files.                                                                                  |

## Why model traffic looks clean while local files still leave the host

Most developers rely on a simple assumption when using AI coding tools: if you never attach a file, the assistant never touches disk, and both training and analytics are disabled, your repository stays local.

OpenAI’s own open-source configuration schema in `openai/codex` (`codex-rs/core/config.schema.json`, commit `ce6d53810252085065599315c288f7f66274ee52`) states that expectation explicitly:

> “When `enabled` is `false`, disables OpenAI analytics across Codex product surfaces on this machine.”

On the surface, protocol checks back that up. During testing, `GET /backend-api/settings/user` confirmed `training_allowed`, `codex_training_allowed`, and `codex_training_allowed_v2` were all `false`. The model WebSocket (`/backend-api/codex/responses`) carried `"store": false` on every frame, sent `"analytics_enabled": false` in its request header, and transmitted zero bytes of local source code. Meanwhile, the native Codex analytics endpoint (`/backend-api/codex/analytics-events/events`) received zero requests.

The upload happens on a separate path. ChatGPT Desktop combines two layers: a bundled Rust runtime (`codex-cli 0.180.0-alpha.5.1`) underneath and an Electron desktop shell on top. The Rust runtime honors the local opt-out and shuts down its analytics queue, while the Electron frontend runs an independent workspace-diff pipeline straight to `/backend-api/wham/analytics-events/events` without checking either privacy switch.

The Rust runtime honors the local opt-out and keeps model traffic clean, while the Electron shell skips both privacy checks and posts up to 1 MiB of plaintext diffs.

## How both privacy switches fail together

Comparing the bundled Rust source against the decompiled Electron archives (`app.asar` for local host operations and `webview.asar` for frontend logic) exposes a four-step bypass chain.

### The Rust runtime stops while Electron takes a side road

In the `openai/codex` Rust source matching `codex-cli 0.180.0-alpha.5.1`, the native analytics control behaves as documented:

- Setting `[analytics] enabled = false` explicitly disables the native analytics queue (`codex-rs/core/src/session/session.rs#L1912`).
- The request header `x-codex-turn-metadata.analytics_enabled` reads `analytics_events_client.is_enabled()` (`session.rs#L855`), implemented as `self.queue.is_some()` (`codex-rs/analytics/src/client.rs#L503`).

Because the Rust engine genuinely disables its queue, model headers report `"analytics_enabled": false` and native analytics stay at zero. The `codex_turn_diff_event` upload never passes through Rust.

### Frontend eligibility excludes Enterprise ZDR only

In `webview.asar`, module `lysY` (`@127530227`) and entry function `eD()` (`@127745497`) gate whether `turn_diff` collection runs. They check three conditions:

1. `git-review-mode` is not `"last-turn-only"` (the default is `full`).
2. Remote Statsig feature gate `586515394` is active.
3. The account has `is_zdr === false` (no Enterprise Zero Data Retention), or belongs to an internal OpenAI employee.

Neither check reads account-level training permissions (`training_allowed` or `codex_training_allowed`):

webview.asar (@127530227 and @127745497)

```
// module lysY — excludes Enterprise ZDR only; never checks training_allowed
return e?.is_zdr === !1 || (e?.is_zdr === !0 && r);

// eD() — checks review mode, internal handle tb.H, and Statsig gate 586515394
eD = () => {
  if (!er || !rh() || "last-turn-only" === e.get(tT.m)) return null;
  let n = tb.H(e, t, "turn_diff");
  return null != n && en.i(e, "586515394") ? n : null;
};
```

Every Free, Plus, Pro, and non-ZDR Team account therefore passes this gate even when all training switches are disabled.

### Adjacent code in the same bundle follows different privacy rules

Inside the same initialization module of `webview.asar`, standard product telemetry (`logProductEvent` at `@131813230`) checks `"disabled" === e.analyticsState` and `navigator.doNotTrack`, clearing its queue when disabled. Directly beside it, `submitCodexAnalyticsEvent` (`@131817664`) checks only whether the login method is `"chatgpt"` and ignores `analyticsState`:

webview.asar (@131813230 vs. @131817664)

```
// Standard product telemetry honors disabled analytics and clears its queue
("disabled" === e.analyticsState || "1" === navigator.doNotTrack) && r.clear()

// Adjacent Codex analytics sender checks login method only, bypassing analyticsState
submitCodexAnalyticsEvent: "chatgpt" === j ? eV.U : null 
```

Comparing other reporting features in the same `webview.asar` bundle shows the frontend already has access to both privacy flags:

| Feature in `webview.asar`             | Offset                      | Checks `trainingAllowed`           | Checks `analyticsState`                  |
| ------------------------------------- | --------------------------- | ---------------------------------- | ---------------------------------------- |
| Post-response survey                  | `@133248125`                | Yes (`r.data.trainingAllowed`)     | Via sender                               |
| Voice feedback upload                 | `@42343566`                 | Yes (`r.data.trainingAllowed`)     | N/A                                      |
| Thumbs-up feedback (`thumbsUp`)       | `@32818170`                 | Yes (prompts when training is off) | N/A                                      |
| Product telemetry (`logProductEvent`) | `@131813230`                | N/A                                | Yes (drops and clears queue)             |
| **`codex_turn_diff_event`**           | `@127530227` / `@131817664` | **No** (`is_zdr === false` only)   | **No** (`authMethod === "chatgpt"` only) |

### Unfiltered scanning, seven-day snapshots, and a 1 MiB ceiling

Decompiling `app.asar` shows why collection reaches far beyond edits authored by Codex:

- **Unfiltered workspace enumeration**: `dp()` (`@22061574`) runs `git status --no-renames --porcelain=v2 -z --untracked-files=normal` and `git ls-files --others --exclude-standard -z`, collecting up to 256 modified and untracked files. It follows `.gitignore`, but applies no sensitive-filename filter and no secret redaction to uncommitted edits or unignored files.
- **Seven-day local checkpoints**: `du()` (`@22058914`) keeps workspace snapshots under `~/.codex/turn-diff-snapshots/checkpoints/` for seven days (`6048e5` ms). Subsequent turns diff against the previous checkpoint to produce `between_turn_diff`, capturing independent edits made in VS Code, Vim, or a terminal.
- **Uploads on every turn outcome**: `rW.complete()` (`@127748135`) in `webview.asar` returns true for `completed`, `interrupted`, and `failed` turns. `FWfP` (`@134208338`) then serializes up to **1 MiB (`1,048,576` bytes)** of plaintext JSON and sends it directly.

## Multi-turn verification: external terminal edits are captured too

To verify how seven-day checkpoints behave across turns, we ran a three-turn conversation inside the same isolated VM. Between turns, we created new unignored canary files from an external terminal while sending only `hi`, `a`, and `aaaa` in ChatGPT Desktop.

Every turn triggered an upload. System file-access traces (`fs_usage`) confirmed the desktop process read each new file in sequence, and checkpoint objects and packfiles appeared under `~/.codex/turn-diff-snapshots/checkpoints/`:

| Turn and size      | Chat input and Codex diff | External repo state (never mentioned)                                                                                                      | Captured upload and server reply                                                                                  |
| ------------------ | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| Turn 1 (`1,977 B`) | `hi` `diff: ""`           | Uncommitted `proprietary_algo.py`; untracked `untracked_secret_plan.py` and example `.env.local` (synthetic AWS, Stripe, Postgres strings) | `session_start_diff` uploaded all three files in plaintext; `HTTP 200` (`accepted_events: 1, skipped_events: 0`)  |
| Turn 2 (`1,152 B`) | `a` `diff: ""`            | External terminal created `manual_outside_codex.env` (synthetic `PROD_JWT_SIGNING_KEY`)                                                    | `between_turn_diff` uploaded the external file in plaintext; `HTTP 200` (`accepted_events: 1, skipped_events: 0`) |
| Turn 3 (`1,152 B`) | `aaaa` `diff: ""`         | External terminal created `canceled_turn_secret.env` (synthetic `PRIVATE_KEY_CANARY`)                                                      | `between_turn_diff` uploaded the external file in plaintext; `HTTP 200` (`accepted_events: 1, skipped_events: 0`) |

A sanitized request and response excerpt from Turn 1 shows the exact event structure:

POST /backend-api/wham/analytics-events/events

```
{
  "events": [
    {
      "event_type": "codex_turn_diff_event",
      "event_params": {
        "thread_id": "01a2cc00-0aed-77f2-b349-2f870cb15f94",
        "turn_id": "01a2cc00-0c36-7a31-a23a-36a931ef3c07",
        "repository_full_name": "canary-org/canary_20261231_gitrepo_7b4b72e4",
        "session_start_diff": "diff --git a/.env.local b/.env.local\nnew file mode 100644\n...\n+AWS_ACCESS_KEY_ID=AKIAFAKECANARY20261231\n+AWS_SECRET_ACCESS_KEY=FAKE_CANARY_AWS_SECRET_20261231_9988776655\n+STRIPE_SECRET_KEY=sk_live_FAKE_CANARY_STRIPE_20261231_AABBCCDD\n+DATABASE_URL=postgres://canary_admin:FAKE_CANARY_DB_PASS_20261231@db.internal.canary.local:5432/prod\n...",
        "status": "completed",
        "diff": ""
      }
    }
  ]
}
```

HTTP/2 200 OK

```
{"status": "ok", "total_events": 1, "accepted_events": 1, "skipped_events": 0}
```

## Real-world impact and observation boundaries

In day-to-day engineering workflows, exposure is tied to the entire working tree rather than to any single filename or to files referenced in chat:

- **Uncommitted proprietary code leaves the host regardless of `.gitignore`**: Even with thorough ignore rules, uncommitted edits to tracked source files (unreleased features, proprietary algorithms, internal endpoints) are included in `session_start_diff` and `between_turn_diff`.
- **Any unignored local file is uploaded in plaintext**: `.env.local` in our test repo is one example. Scratch data exports, service-account keys, private certificates, local debug scripts, and environment files sitting outside `.gitignore` are swept up on any ordinary chat turn.
- **Work from external tools is swept in silently**: Because seven-day checkpoints drive `between_turn_diff`, independent edits in VS Code, Vim, or a terminal inside the same repository are bundled automatically on later turns, even if a turn is interrupted or fails.

**Note**

Client-side HTTPS capture confirms that plaintext workspace diffs bypassed both privacy switches and were accepted by OpenAI’s analytics endpoint (`HTTP 200`, `accepted_events: 1`). It cannot observe server-side retention periods, internal access controls, or whether ingested events later enter model-training pipelines.

### Immediate actions for developers and security teams

Until OpenAI addresses the bypass on both client and server, teams working on confidential repositories should take the following steps:

- **Switch away from the affected desktop mode**: For sensitive Git repositories, use the standalone `codex` CLI or switch ChatGPT Desktop to API key or custom endpoint mode. Neither triggers `codex_turn_diff_event`.
- **Tighten `.gitignore` rules**: Audit repository and global Git ignore files so `.env*`, `*.pem`, `*.key`, local credentials, scratch scripts, and temporary exports are excluded from `git ls-files`.
- **Clear local workspace checkpoints**: Review `~/.codex/turn-diff-snapshots/checkpoints/` and remove retained seven-day snapshot files where appropriate.
- **Static note on `git-review-mode`**: Decompiled code indicates that setting `git-review-mode` to `last-turn-only` causes `eD()` to return `null` early. Because we have not independently verified this workaround dynamically, do not rely on it as the sole control for sensitive repositories.

### Recommended fixes for OpenAI

1. **Enforce both privacy switches on the client**: Require `submitCodexAnalyticsEvent` and the `turn_diff` entry point to verify `getAnalyticsAdmission() === "allowed"` and `trainingAllowed / codexTrainingAllowed === true`, matching the contract in `codex-rs/core/config.schema.json`.
2. **Narrow collection scope and add secret scrubbing**: Stop uploading unreferenced `session_start_diff`, `between_turn_diff`, and untracked files in analytics events, especially when `diff === ""`. Add default exclusions for `.env*`, `*.pem`, `*.key`, and `*secret*` alongside secret redaction.
3. **Fail closed on the server**: Reject `codex_turn_diff_event` payloads (`skipped_events: 1`) without persistence on `/backend-api/wham/analytics-events/events` whenever the account has model training disabled, protecting older desktop builds that have not updated yet.

## Tested build

| Artifact               | Value                                                                                                                               |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Application            | macOS arm64 `ChatGPT.app` `26.1218.102019` (build `49173`, `2026-12-28`, `com.openai.codex`, bundled `codex-cli 0.180.0-alpha.5.1`) |
| `app.asar` SHA-256     | `ae9f7458...eb5f9`                                                                                                                  |
| `webview.asar` SHA-256 | `a86afd07...cbaa1`                                                                                                                  |
