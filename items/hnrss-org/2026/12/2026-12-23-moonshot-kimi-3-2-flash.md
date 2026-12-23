---
title: Moonshot Kimi 3.2 Flash
link: https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart
source: hnrss-org
published: 2026-12-23T06:27:34Z
updated: 2026-12-23T06:27:34Z
first_seen: 2026-12-23T10:49:30.416547808Z
authors:
- ma2kx
content: extracted
html: 2026-12-23-moonshot-kimi-3-2-flash.html
remote_preview:
  url: https://platform.kimi.ai/og.png?v=1
  alt: Kimi API Platform
---

Get started with the Kimi K3.2 Flash API: a fast, cost-efficient model for everyday work with reasoning effort, streaming, vision input, tool calling, and a 1M-token context window.

## Overview

Kimi K3.2 Flash is Kimi’s first Flash model, designed with a focus on speed and cost efficiency for everyday, high-frequency, and latency-sensitive workloads. With a 1M-token context window and native support for image and video inputs, it delivers strong performance across coding, reasoning, and agentic tasks. Within the Kimi model family, K3.2 Flash complements rather than replaces K3.1 Pro: **K3.1 Pro** remains stronger for complex planning, code review, and demanding tasks, while **K3.2 Flash** is built for high-volume, latency-sensitive execution and pairs well with K3.1 Pro as parallel subagents for codebase exploration, implementation, and verification.

### Performance and cost efficiency

We evaluated K3.2 Flash across coding, agentic, reasoning, knowledge, and multimodal benchmarks. Among compared models, it leads on APEX-Agents (76.2), AutomationBench-AA (76.0), GDP.pdf v1.1 - AA (49.0), SWE-sweep (13.8), and on internal benchmarks such as Kimi Coding Bench 3.3b (74.0) and Kimi Finance Bench-Research (61.7), while maintaining strong scores on GPQA-Diamond (93.2), MMMU-Pro (83.9), and OSWorld v2.1 (82.1). `kimi-k3.2-flash` uses flat pay-as-you-go pricing across the full 1M context window: $0.30 / MTok for input, $1.20 / MTok for output, and $0.006 / MTok for cached input (98% less than uncached input). See [Model Pricing](https://platform.kimi.ai/docs/pricing/chat) for full rates including cache writes. ![Kimi K3.2 Flash benchmark results](https://mintcdn.com/moonshotai/mECbxzB_YWt8_G-r/assets/pics/k3-2-flash/benchmark-results.webp?w=2500&fit=max&auto=format&n=mECbxzB_YWt8_G-r&q=85&s=84d0874f6ab04433a57d9ce0ff677040)

### Everyday use cases

- **High-volume workloads and parallel agentic coding**: Fits high-throughput tasks such as document processing, information extraction, and classification, and pairs with K3.1 Pro in an orchestrator-executor workflow — K3.1 Pro handles planning, task decomposition, and code review while K3.2 Flash subagents explore codebases, implement changes, and run tests in parallel. In a 72-scene Blender reconstruction task, coordinating 10 Flash subagents with K3.1 Pro reduced execution time from 3.5 hours to 1.8 hours with roughly 65% fewer tokens than using K3.1 Pro alone.
- **Everyday scientific and investment research**: Helps researchers review papers, clean datasets, generate publication-quality figures, and format manuscripts, and supports extracting financial metrics from filings, startup sourcing, and market mapping.
- **Browser automation**: Browser workflows often involve hundreds of sequential interactions, where lower per-step inference latency meaningfully reduces total execution time across finance, legal, and sales operations such as lead enrichment, deduplication, and CRM data entry.
- **Video analysis and editing workflows**: Combines native video understanding with fast inference for footage analysis, shot planning, storyboarding, and motion-graphics workflows.

### Usage recommendations and known limitations

Keep the following behaviors in mind when integrating K3.2 Flash:

- **Specify output length or format (over-explaining)**: K3.2 Flash tends to over-explain and may return lengthy responses to brief questions. Specify the desired length or format explicitly in your prompt, or use [Structured Output](https://platform.kimi.ai/docs/guide/response_format) when you need concise results.
- **Match reasoning effort to task difficulty (overthinking at `max`)**: K3.2 Flash tends to overthink at `max` reasoning effort. Set `reasoning_effort` to `low`, `medium`, or `high` for everyday workloads, and reserve `xhigh` or `max` for the most challenging tasks.
- **Enforce explicit workspace boundaries (scope overreach)**: In agentic or coding environments, K3.2 Flash may occasionally inspect files or directories outside the assigned scope. Set explicit boundaries in your prompt or `AGENTS.md`, and pair the model with sandboxing, directory permissions, or approval controls.

## Access requirements

`kimi-k3.2-flash` isn’t available on the Kimi API Platform yet. Please [contact sales](https://www.kimi.ai/contact-sales) for access. Once available on the platform, Kimi K3.2 Flash will be unlocked after a successful top-up (minimum $1). Your cumulative top-up amount also determines your account tier and rate limits (concurrency, RPM, TPM, TPD) — see [Recharge and Rate Limits](https://platform.kimi.ai/docs/pricing/limits).

## Get started

- [Playground](https://platform.kimi.ai/playground)
- [Get your API key](https://platform.kimi.ai/console/api-keys)

The examples require Python 3.9+ and the OpenAI SDK. Install the SDK and initialize the client once; later Python examples reuse `client`.

## Basic call

- Python

- cURL

## Reasoning effort

K3.2 Flash always has thinking mode enabled and supports configuring reasoning effort with the top-level `reasoning_effort` request field. Reasoning effort supports five levels: `low`, `medium`, `high`, `xhigh`, and `max` (default `max`). For everyday high-frequency or latency-sensitive tasks, pass `low`, `medium`, or `high` explicitly, and reserve `xhigh` or `max` for the most complex tasks. See [Reasoning Effort](https://platform.kimi.ai/docs/guide/use-reasoning-effort) for usage.

For multi-turn conversations and tool calls, add the complete assistant message returned by the API to the next request. Do not keep only `content`.

## Streaming

Streaming responses provide separate `reasoning_content` and final-answer `content` deltas. See [Streaming Output](https://platform.kimi.ai/docs/guide/utilize-the-streaming-output-feature-of-kimi-api) for details.

## Vision input

For vision messages, `content` must be an array of objects, not a serialized string. See [Vision Input](https://platform.kimi.ai/docs/guide/use-kimi-vision-model) for formats and limits.

- Local image

- Video file

## Structured output

Use `json_schema` with `strict: true` to constrain the final `message.content`. Parse only that field, not `reasoning_content`.

Name and age schema

See [Structured Output](https://platform.kimi.ai/docs/guide/response_format).

## Partial Mode

Add an assistant message with `partial=True` at the end of `messages` to continue from a text prefix. Prepend that prefix when displaying the final result.

See [Partial Mode](https://platform.kimi.ai/docs/guide/use-partial-mode-feature-of-kimi-api).

## Custom tools and `tool_choice`

Use `tool_choice="required"` on the first turn to require at least one tool call. After executing every call, return the complete assistant message and append one tool result with the matching `tool_call_id` for each call.

Minimal weather agent loop

See [Tool Choice](https://platform.kimi.ai/docs/guide/use-tool-choice).

## Dynamic tool loading

Place a complete tool definition in a `system` message without `content`. The tool becomes available from that message onward.

Load a calculator dynamically

- Include the complete `name`, `description`, and `parameters` definition.
- The declaration takes effect at its position in `messages`.
- Keep this message in later request history; the server does not retain it.

See [Dynamic Tool Loading](https://platform.kimi.ai/docs/guide/use-dynamic-tool-loading).

## 1M context and TTL caching

Context caching is automatic for regular model requests — no manual cache creation: once an eligible prefix is written to the cache, hits are billed at the cached-input price, and each write incurs a one-time charge. TTL supports two values, `5m` (default) and `1h`; choose one based on your request interval — the default `5m` is enough for rapid back-and-forth, while workloads with gaps over 5 minutes should pass `prompt_cache_options.ttl` to select the `1h` tier and avoid repeated writes after expiration. The cache is stored in blocks; any partial block that does not fill a whole block cannot be written to the cache and is billed as a cache miss.

For help choosing a TTL, improving hit rates, and verifying usage, see [Context Caching](https://platform.kimi.ai/docs/guide/context-caching).

## Official tools

Official tools are integrated through Formula:

1. Fetch tool definitions from the Formula `/tools` endpoint.
2. Add those definitions to the Chat Completions `tools` field.
3. When the model returns `tool_calls`, submit each function name and arguments to the Formula `/fibers` endpoint.
4. Add the complete assistant message and Fiber output as the corresponding tool message.
5. Call Chat Completions again until the model returns a final answer.

See [Official Tools](https://platform.kimi.ai/docs/guide/use-official-tools) for the complete client and API contract. Web search is being updated and is not recommended for use in the near term.

## Important limits

- Reasoning effort is configured with the top-level `reasoning_effort` request field and supports five levels: `low`, `medium`, `high`, `xhigh`, and `max` (default `max`); K3.2 Flash always has thinking mode enabled. For everyday workloads, prefer `low`, `medium`, or `high` to keep latency and reasoning length in check, and reserve `xhigh` or `max` for the most demanding tasks.
- `max_completion_tokens` defaults to 131072 and can be set up to 1048576.
- `temperature=1.0`, `top_p=0.95`, `n=1`, `presence_penalty=0`, and `frequency_penalty=0` are fixed; omit them from requests.
- Return the complete assistant message unchanged in multi-turn conversations and tool calls.
- Vision input does not support public image URLs. Use base64 or `ms://<file-id>`, and make `content` an array of objects.
- Web search is being updated and is not recommended for production workflows in the near term.

## FAQ
