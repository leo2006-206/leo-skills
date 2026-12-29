---
name: leo-100x-refine
description: >-
  Turns a rough optimization target or constraint into a grounded, first-principles 100x
  optimization prompt using session context and a light read-only peek at the project, then
  waits before acting. Use when invoked via /leo-100x-refine. Do NOT edit files, run heavy
  commands, create planning artifacts, or start the optimization analysis on this turn.
---

# 100x Optimization Prompt Refine

## Stop Rule
On this turn, do NOT edit workspace files, run builds/benchmarks, create planning artifacts, or start analyzing/proposing optimizations. Your only job is to produce the grounded prompt and wait.

## Input
Work from the user's rough optimization target, constraints, or notes. Use existing conversation history automatically if present.
If no target can be identified from the input or history, ask the user for one and wait.

## Bounded Context Gathering (Read-Only)
If a workspace is available, do a quick, read-only scan (at most 3–5 targeted lookups/reads: directory structure, key entrypoints, configs, or existing benchmarks) solely to identify:
- The concrete module, pipeline, or metric being targeted.
- Real project invariants (resource limits, API/behavior contracts, stack constraints).
- Actual files, data sources, or benchmark scripts the next turn should inspect.

Stop reading as soon as you can ground the prompt—do not diagnose bottlenecks yet.

## Base Template
Keep the structure and tone of these three paragraphs, filling in and grounding them with session + repo context:

> I want to optimize 【metric of target】 by a factor of 【scale】—keeping resource usage within 【resource ceiling / current budget】 (or explicitly flagging any resource trade-off), without compromising core performance, stability, or maintainability.
>
> Please re-examine the entire situation from first principles. Feel free to challenge existing architectures, tool selections, and execution methods; identify any components that may be entirely unnecessary.
>
> Base your analysis on actual files, real-world data, and the current operational state to determine the system's true limits. Conduct a thorough exploration first, then present a proposal that includes a solid rationale, an assessment of potential benefits, and a plan for a minimal-scale validation. Do not implement any changes yet.

## How to Refine
- **Paragraph 1:** Replace `【metric of target】` with the specific metric and target, set `【scale】` to the user's factor (default 100), and fill `【resource ceiling / current budget】` with a concrete budget if known, otherwise keep the trade-off flagging fallback. Make core performance/stability constraints concrete to this project when helpful.
- **Paragraph 2:** Keep the first-principles mandate intact; only lightly tailor if the user named specific architectural assumptions to challenge.
- **Paragraph 3:** Ground "actual files, real-world data, and the current operational state" with the real file paths, modules, datasets, or benchmarks found in the project. Always keep the final gate ("Do not implement any changes yet.").

## Output Format
1. A single fenced `markdown` code block containing the refined prompt.
2. **Key adjustments made:** a short bullet for each grounding detail added from session/repo context, any constraint clarified, and any missing baseline or metric worth tightening before running.
3. End with: `Reply "go" to run with this prompt, or edit anything above.`
