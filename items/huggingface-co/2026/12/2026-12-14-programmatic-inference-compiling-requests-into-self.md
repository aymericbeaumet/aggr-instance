---
title: 'Programmatic Inference: Compiling Requests into Self-Verifying Programs'
link: https://huggingface.co/blog/ibm-research/programmatic-inference
source: huggingface-co
published: 2026-12-14T21:49:44Z
updated: 2026-12-14T21:49:44Z
first_seen: 2026-12-14T23:15:42.436311518Z
content: extracted
html: 2026-12-14-programmatic-inference-compiling-requests-into-self.html
remote_preview:
  url: https://cdn-uploads.huggingface.co/production/uploads/607a8623921db717010c7cae/e-Fg8AtOzE899JCL8V6EK.gif
---

[Granite technology demonstration](https://huggingface.co/spaces/ibm-granite/programmatic-inference) · IBM Research

A language model can get the substance of a request right and still miss a checkable requirement. For example, a sentence may exceed a word limit, items may appear in the wrong order, or a total may not match the values in a table. Detecting and correcting these mistakes falls to the application or agent harness, which must check the returned answer and decide how to retry or revise it.

At IBM Research, we built Programmatic Inference (*ProgInf*) to address this (Figure 1). It has two parts: a *Program Generator* that writes a request-specific Python program, and an *Executor* that answers the program’s model calls. We demonstrate this approach with [Granite 4.1](https://huggingface.co/ibm-granite/granite-4.1-8b): the generator is trained using a lightweight LoRA adapter, while the executor uses the Granite base model without the adapter or further training.

The generator writes programs using [Mellea](https://github.com/generative-computing/mellea),[\[1\]](https://huggingface.co/blog/ibm-research/programmatic-inference#fn1) an open-source Python library that supports model calls, checks, and repair. These programs combine Python computation and control flow with model calls for language and reasoning. The generator learns to identify the request’s stated or implied requirements and express them as Python checks or model judgments. When a check fails, the program can retry the associated call with feedback, up to a fixed attempt budget.

[![Animation comparing direct inference with Programmatic Inference on a FollowBench request for a table explaining daytime Moon visibility. Python checks the table structure and explanation lengths; a model judgment checks the explanations. A header-only first attempt fails both checks. The complete table on the second attempt passes, and the endpoint returns the answer, program, and trace.](https://huggingface.co/datasets/ibm-research/programmatic-inference-blog-assets/resolve/main/blog/programmatic-inference/figure-1-moon-hires.gif)](https://huggingface.co/datasets/ibm-research/programmatic-inference-blog-assets/resolve/main/blog/programmatic-inference/figure-1-moon-hires.gif)

**Figure 1.** One request, and the two ways to answer it. Top: the model answers in one pass and nothing checks the result. Bottom: *ProgInf* writes a program with checks, runs it using the Granite base model, and retries the call whose check fails, here replacing a header-only answer with a complete table that passes the Python check and model judgment. Only the Program Generator is trained.

*ProgInf* is a training and inference recipe that can be applied to different models. We demonstrate it with Granite 4.1 at two sizes, 3B and 8B. Across seven instruction-following benchmarks, *ProgInf* raises average scores by 4.7 points at 3B and 5.3 points at 8B compared with the same models answering directly. Further, 3B with *ProgInf* reaches the instruction-following performance of direct 8B (average score: 42.1 vs. 41.0).

*ProgInf* offers three benefits to developers of AI applications and agents:

- **Requirements checked during inference:** The generator derives checks from the request and incorporates them into the program, so outputs can be checked before the endpoint returns the answer.
- **Repair where a check fails:** Feedback guides retries of the affected model call, preserving the program and any completed work from other calls.
- **An answer you can inspect:** The answer comes with the program and a trace showing what was checked, which calls were retried, and which checks remained unsatisfied.

*ProgInf* builds on earlier work. Reasoning methods such as [PAL](https://arxiv.org/abs/2211.10435) and [Program of Thoughts](https://arxiv.org/abs/2211.12588) use model-generated code to compute answers, while frameworks such as [DSPy](https://arxiv.org/abs/2310.03714), [LMQL](https://arxiv.org/abs/2212.06094) and [SGLang](https://arxiv.org/abs/2312.07104) let developers structure programs around model calls. Other approaches, including [TICK](https://arxiv.org/abs/2410.03608), [neuro-symbolic verification](https://arxiv.org/abs/2601.17789) and [VeriMAP](https://arxiv.org/abs/2510.17109), generate checklists, verifiers or plans to check and revise answers. *ProgInf* trains a model to bring model calls, generated checks, and local repair together in a complete program for each request.

## How Programmatic Inference works

[![Animation: the Program Generator compiles a request into a program. The runtime executes the program, sends model calls to the Executor and applies the generated checks. When a check fails, the runtime retries the associated call with feedback.](https://huggingface.co/datasets/ibm-research/programmatic-inference-blog-assets/resolve/main/blog/programmatic-inference/figure-2-moon-hires-v3.gif)](https://huggingface.co/datasets/ibm-research/programmatic-inference-blog-assets/resolve/main/blog/programmatic-inference/figure-2-moon-hires-v3.gif)

**Figure 2.** The Program Generator compiles a request into a program with model calls and checks. The runtime executes it using the Executor and retries calls whose checks fail, within the attempt budget.

At the endpoint, a vLLM-hosted Granite base model serves both roles: program-generation requests use the ProgInf LoRA, while the program’s model calls use the base model without the adapter. The service runs the generated Python in a resource-limited sandbox and provides the Mellea session and helpers. The program specifies the calls, checks, and repair strategy; the service returns the answer, code, and execution trace (Figure 2).

### A worked example

This task from [FollowBench](https://aclanthology.org/2024.acl-long.257) asks for a short factual table with several constraints:

> List and explain, in a table format with columns "Reason" and "Explanation", three reasons why the moon can be visible during the day. Each explanation should not exceed 20 words in length.

The 8B Program Generator combines two types of validation. A Python validator checks the column headings, three data rows, two columns per row, and the 20-word limit for each explanation. A second requirement uses a model judgment to assess whether the explanations address why the Moon is visible during the day.

The program attaches both requirements to the same model call. Here is the generated requirement list; `validate_table` contains the Python checks:

```python
table_reqs = [
    Requirement(
        "The table must have columns 'Reason' and 'Explanation' and exactly three rows, each explanation no more than 20 words.",
        validation_fn=simple_validate(validate_table)
    ),
    Requirement(
        "Each explanation must actually explain why the moon can be visible during the day."
    ),
]
```

`m.instruct()` sends the prompt to the Executor and applies the requirements and repair strategy. Expand the block below to see the full generated program, including its opening rationale comment.

See the full generated program

```python
# The user asks for a single deliverable: a table that lists three reasons why the moon can be visible during the day, with each reason in a “Reason” column and a brief explanation in an “Explanation” column. The table must have exactly two columns named “Reason” and “Explanation”, contain three rows (one for each reason), and each explanation must be no longer than twenty words. Because the content of the reasons and explanations is not supplied in the instruction, they must be generated by the LLM at runtime. The only constraints that can be checked deterministically are the column headings, the row count, and the word‑count limit for each explanation; these are enforced with `Requirement` objects that use `simple_validate`. The semantic requirement that the explanations actually explain why the moon can be seen during the day is expressed as a description‑only `Requirement`, letting the LLM judge it. A single `m.instruct` call is sufficient because the whole table is produced in one piece, and the `RepairTemplateStrategy` will automatically retry if any of the hard constraints fail. The final table string is assigned to `result`.

import re

def validate_table(out):
    lines = [l for l in out.strip().splitlines() if l.strip()]
    if len(lines) < 3:
        return (False, "Not enough lines for header, separator, and rows")
    header = lines[0]
    if not re.search(r'\bReason\b', header, re.IGNORECASE) or not re.search(r'\bExplanation\b', header, re.IGNORECASE):
        return (False, "Header must contain 'Reason' and 'Explanation'")
    # separator line should contain at least two dashes
    if not re.search(r'^\s*\|?\s*[-\s|:]+\s*\|?\s*[-\s|:]+\s*\|?\s*$', lines[1]):
        return (False, "Missing or malformed separator line")
    # rows
    rows = [l for l in lines[2:] if l.strip()]
    if len(rows) != 3:
        return (False, f"Expected 3 rows, found {len(rows)}")
    for i, row in enumerate(rows, 1):
        parts = [p.strip() for p in row.strip().strip('|').split('|')]
        if len(parts) != 2:
            return (False, f"Row {i} does not have exactly 2 columns")
        explanation = parts[1]
        wc = len(explanation.split())
        if wc > 20:
            return (False, f"Explanation in row {i} has {wc} words, exceeds 20")
    return (True, "")

table_reqs = [
    Requirement(
        "The table must have columns 'Reason' and 'Explanation' and exactly three rows, each explanation no more than 20 words.",
        validation_fn=simple_validate(validate_table)
    ),
    Requirement(
        "Each explanation must actually explain why the moon can be visible during the day."
    ),
]

table = m.instruct(
    "List and explain, in a table format with columns \"Reason\" and \"Explanation\", three reasons why the moon can be visible during the day. Each explanation should not exceed 20 words in length.",
    requirements=table_reqs,
    strategy=RepairTemplateStrategy(loop_budget=3, requirements=table_reqs),
    return_sampling_results=False
).value

result = table
```

In the recorded run, the first attempt returns only a table header. Both requirements fail: the Python validator finds an incomplete table, and the model judge finds no explanations. Mellea retries the call with feedback, and the second attempt returns a complete table that passes both checks (Table 1).

**Table 1.** The two attempts at the table-generation call and the checks that triggered repair.

| Attempt | Python validator                                                                                | Model judgment                                                                     |
| ------- | ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| 1       | Fail: “Not enough lines for header, separator, and rows.”                                       | Fail: the output contains a header but no explanations of daytime Moon visibility. |
| 2       | Pass: three data rows with two columns, the required headers, and explanations within 20 words. | Pass: the explanations address daytime Moon visibility.                            |

See the returned answer

| Reason                           | Explanation                                                                                |
| -------------------------------- | ------------------------------------------------------------------------------------------ |
| The Moon's Orbit                 | The Moon orbits Earth, placing it in the sky at various times, including daytime.          |
| Brightness Relative to Sunlight  | The Moon reflects sunlight; when positioned away from the Sun's glare, it becomes visible. |
| Earth's Rotation and Perspective | Earth's rotation and the Moon's position relative to the Sun allow for daytime visibility. |

Mellea keeps the program and its checks fixed while retrying the call. The generated program allows up to three attempts; this run stops after the second, when both requirements pass. This example uses one model-call site, so its retry regenerates the table. Programs with several calls can retain completed work from other steps.

The trace shows which generated checks ran and whether they passed. It cannot reveal a requirement that the program omitted or interpreted incorrectly. If the attempt budget runs out, the returned answer may still fail a check.

## Results against direct inference

We compare each Granite 4.1 model answering directly (one plain model call, with no program, checks or repair) with the same model plus *ProgInf*, on ten benchmarks: seven for instruction following and three capability probes (FinanceReasoning, CUTE for string manipulation, and TreB for table question answering). We evaluate final answers independently of the programs’ own checks, using each benchmark’s native metric. The averages use the TreB LLM-judge score, counting TreB once (Table 2).[\[2\]](https://huggingface.co/blog/ibm-research/programmatic-inference#fn2)

**Table 2.** Scores for each Granite 4.1 model answering directly and with *ProgInf*. Δ is the gain in points.

| Benchmark                              | 3B Direct | 3B ProgInf | 3B Δ | 8B Direct | 8B ProgInf | 8B Δ  |
| -------------------------------------- | --------- | ---------- | ---- | --------- | ---------- | ----- |
| **Instruction following**              |           |            |      |           |            |       |
| IFEval                                 | 81.5      | 85.2       | +3.7 | 83.5      | 88.8       | +5.3  |
| IFBench                                | 31.7      | 41.4       | +9.7 | 29.7      | 39.7       | +10.0 |
| FollowBench                            | 40.6      | 48.2       | +7.6 | 50.0      | 54.9       | +4.9  |
| AgentIF                                | 18.3      | 21.1       | +2.8 | 20.7      | 23.7       | +3.0  |
| PLAIDEval                              | 5.0       | 6.2        | +1.2 | 7.0       | 8.2        | +1.2  |
| ManyIFEval                             | 47.0      | 54.9       | +7.9 | 55.6      | 63.0       | +7.4  |
| WildIFEval                             | 37.5      | 37.8       | +0.3 | 40.9      | 46.4       | +5.5  |
| **Capability probes**                  |           |            |      |           |            |       |
| FinanceReasoning                       | 56.9      | 60.6       | +3.7 | 73.8      | 75.0       | +1.2  |
| CUTE                                   | 62.5      | 69.6       | +7.1 | 61.9      | 75.5       | +13.6 |
| TreB, exact match                      | 13.4      | 18.5       | +5.1 | 0.1       | 19.0       | +18.9 |
| TreB, LLM judge                        | 47.3      | 47.0       | -0.3 | 60.8      | 58.4       | -2.4  |
| **Average, instruction following (7)** | **37.4**  | **42.1**   | +4.7 | **41.0**  | **46.3**   | +5.3  |
| **Average, all 10**                    | **42.8**  | **47.2**   | +4.4 | **48.4**  | **53.4**   | +5.0  |

[PLAIDEval](https://arxiv.org/pdf/2612.06258) is an IBM benchmark for challenging instruction-following tasks.

On TreB, *ProgInf* is slightly behind under the LLM judge (-0.3 and -2.4) and ahead under exact match (+5.1 and +18.9). Across all ten benchmarks, 3B with *ProgInf* scores 47.2, within 1.2 points of direct 8B (48.4; Figure 3).

[![Average score across all 10 benchmarks](https://huggingface.co/datasets/ibm-research/programmatic-inference-blog-assets/resolve/main/blog/programmatic-inference/figure-3-overall-scores.png)](https://huggingface.co/datasets/ibm-research/programmatic-inference-blog-assets/resolve/main/blog/programmatic-inference/figure-3-overall-scores.png)

**Figure 3.** Average score across all ten benchmarks, 3B and 8B (higher is better).

## Where the gains are largest

*ProgInf* helps most on requests that stack requirements a program can check: counts and lengths, formats, keywords, many constraints at once, and rules shown by examples. Counting and length requirements gain 12.1 points at 3B and 10.9 at 8B. Each label in Figure 4a shows how many tasks fall in that group, and filled markers show gains whose 95% confidence interval excludes zero.

On ManyIFEval at 8B, *ProgInf* gains 11.5 points on requests with five to six instructions and 10.8 with seven to eight, with a smaller gain of 2.2 points at nine to ten (Figure 4b). These results show that its benefit extends beyond individual constraints to requests where several requirements must be satisfied together. At 8B, FollowBench with two constraints (level 2) gains 11.4 points, and the 238 hard FinanceReasoning questions gain 10.3, while easy and medium questions are level. This is the profile of many enterprise requests: a fixed format, length limits, and many small rules at once.

[![Figure 4. Panel (a): gains by requirement type at 3B and 8B, with 95% confidence intervals. Panel (b): ManyIFEval results by instruction count at 8B.](https://huggingface.co/datasets/ibm-research/programmatic-inference-blog-assets/resolve/main/blog/programmatic-inference/figure-4-requirements-and-difficulty-v2.png)](https://huggingface.co/datasets/ibm-research/programmatic-inference-blog-assets/resolve/main/blog/programmatic-inference/figure-4-requirements-and-difficulty-v2.png)

**Figure 4.** **(a)** Score gains over the same model answering directly, by requirement type, with 95% confidence intervals. **(b)** Requests meeting every instruction (requirement) on ManyIFEval at 8B, by number of instructions (200 requests per group). Labels above the bars show point gains.

## The contribution of local repair

We hold the generated programs fixed to isolate the benefit of local repair.[\[3\]](https://huggingface.co/blog/ibm-research/programmatic-inference#fn3) At executor temperature 0, programs without repair improve instruction following by 2.0 points at 3B and 1.9 at 8B; repair adds another 2.3 and 1.7. These gains differ from Table 2, which uses temperature 0.7.

Local repair delivers gains comparable to Best-of-N and rejection sampling with fewer extra generated tokens (Table 3). Re-running or regenerating the whole program helps less. Note that token counts include model-based validation and measure additional generated tokens relative to execution without repair.

| Method               | IF (7)      | All 10      | Extra tokens / task |
| -------------------- | ----------- | ----------- | ------------------- |
| Local repair (used)  | +2.3 / +1.7 | +1.6 / +1.6 | \~188 / ~175        |
| Rejection sampling   | +2.1 / +2.2 | +1.4 / +1.8 | \~319 / ~322        |
| Best-of-N            | +2.7 / +2.1 | +1.9 / +1.6 | \~495 / ~631        |
| Re-run whole program | +0.9 / +0.6 | +0.6 / +0.6 | ≈121 / ≈114         |
| Regenerate program   | +0.8 / +0.5 | +0.4 / +1.1 | ≈460 / ≈380         |

**Table 3.** Five ways to spend extra inference after generating a program. Scores show gains over no repair, in points (3B / 8B). Extra generated tokens per task are all-ten benchmark averages relative to no repair. The repair ablation uses executor temperature 0; sampled alternatives use temperature 0.7 and the mean of three seeds.

## Training the Program Generator

We train the Program Generator to write Mellea programs that answer requests. Along with the program format, it learns to make five decisions:

1. Python or model: which operations to express as Python computation and control flow, and which to delegate to model calls.
2. Which requirements to check: how to identify the request’s constraints and express them as checks.
3. How to check: when to use a Python validator and when to use a model judge.
4. Whether to decompose: when to use one call with checks or several chained steps.
5. How to repair: how to attach a retry strategy that uses failure feedback for the associated call.

We train in two stages, both on a frozen Granite base. First, supervised fine-tuning teaches program construction using approximately 34,000 instruction–program pairs for 3B and 24,000 for 8B. GPT-OSS-120B generates the pairs, and we retain those whose programs execute successfully and pass quality checks. We then train the generator with [Group Relative Policy Optimization (GRPO)](https://arxiv.org/abs/2402.03300), sampling and executing several programs per instruction. Our reward compares programs in pairs using execution, output-quality, and program-quality signals. A passing program beats a failing one. When pass status is tied, a program wins only if it improves at least one signal without worsening any others.

[![Figure 5. Left: instruction-following scores with and without program training. Right: generated programs that fail to run.](https://huggingface.co/datasets/ibm-research/programmatic-inference-blog-assets/resolve/main/blog/programmatic-inference/figure-6-training.png)](https://huggingface.co/datasets/ibm-research/programmatic-inference-blog-assets/resolve/main/blog/programmatic-inference/figure-6-training.png)

**Figure 5.** Left: instruction-following average of the same Granite model answering directly, writing programs untrained (few-shot), and as trained *ProgInf*. Right: share of generated programs that fail to run, with no training (zero-shot and few-shot) and as trained *ProgInf*, across all ten benchmarks, in percent (lower is better). Zero-shot untrained programs score even lower, 7.2 at 3B and 5.2 at 8B.

Training makes the programs usable. Untrained models often write programs that fail to run (74% at 3B and 68% at 8B, zero-shot; Figure 5, right) and score far below a direct answer (Figure 5, left).

We also tested answer-only fine-tuning on the same training instructions, prompting the base model to write programs without program training, and asking it to critique and revise its answers. Across our evaluation tasks, these alternatives did not reproduce *ProgInf*’s instruction-following gains. An agent that split requests into tasks, checked the combined answer and revised failed tasks performed below direct inference at 3B and approximately level at 8B. See our [preprint](https://arxiv.org/pdf/2612.08326) for the methods and full comparisons.

## Try it today

Check out our [hosted technology demonstration](https://huggingface.co/spaces/ibm-granite/programmatic-inference). Try the Moon-table request above and inspect the generated program, checks, and retry trace. Each run may generate a different program, so its checks and results can vary. We’re excited to see what the community builds with *ProgInf*. We plan to share the ProgInf adapter, a toolkit for running the endpoint, and integrations with agent harnesses soon.

## Built on released IBM assets

*ProgInf* builds on IBM’s open-source [Granite models](https://huggingface.co/ibm-granite) and [Mellea library](https://github.com/generative-computing/mellea).

- Granite 4.1 models: [huggingface.co/ibm-granite](https://huggingface.co/ibm-granite)
- Mellea, which runs the programs: [github.com/generative-computing/mellea](https://github.com/generative-computing/mellea)
- Programmatic Inference preprint (arXiv): [arxiv.org/pdf/2612.08326](https://arxiv.org/pdf/2612.08326)
- PLAIDEval preprint (arXiv): [arxiv.org/pdf/2612.06258](https://arxiv.org/pdf/2612.06258)

## Team

*Alphabetical by last name.*

Sungeun An, Danish Contractor, Chad DeLuca, Kshitij Fadnis, Shanmukha Guttula, Rohan Kulkarni, Sadhana Kumaravel, Hima Patel, Siva Sankalp Patel, Sara Rosenthal, Yi Zhou.

## Acknowledgments

David Cox, Abraham Daniels, Nathan Fulton, Kristjan Greenewald, Luis Lastras, Jacob LoRocco, Heiko Ludwig, Tulio Coppola Paronetti, Bobby Wu

## References

\[1\] Mellea: a library for writing generative programs. IBM Research, open source. Code: [github.com/generative-computing/mellea](https://github.com/generative-computing/mellea). Documentation: [docs.mellea.ai](https://docs.mellea.ai/).

\[2\] We pair differences over tasks and report 95% bootstrap confidence intervals. The intervals reflect sampling across tasks, not variation across runs. Our main results use executor temperature 0.7. No benchmark appears in training.

\[3\] We run the repair ablations at executor temperature 0, so absolute scores and gains differ from the main table. For sampled alternatives we use temperature 0.7 and the mean of three seeds. Token counts are generated tokens per task, not latency.
