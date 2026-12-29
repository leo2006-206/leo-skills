---
name: prompt-refine
description: Lightly rephrase and structure a rough user prompt into a clear, standard technical phrasing prompt with brief notes on what changed, then wait before acting.
argument-hint: "[your rough prompt or notes]"
---

# Prompt Refine (Light Gate)

## Stop Rule
Do NOT run tools, edit files, or start executing the task on this turn. Only refine the user's prompt and wait for confirmation.

## Input
Take ONLY the user's rough prompt below. If prior messages exist in this session / project (such as open questions or an earlier proposal), use that context naturally.

## How to Refine
Preserve every decision and the user's intent without adding new requirements or forcing a rigid spec template:
- Fix typos and upgrade rough shorthand into clear, standard technical phrasing.
- Organize the message with natural Markdown structure (put overarching constraints at the top, group numbered answers cleanly, end with a clear next step).
- Make implied boundaries explicit (e.g., turning casual dismissals into clear exclusions) without inventing extra sections that don't fit the prompt.

## Output Format
1. **Refined prompt** inside a single fenced `markdown` code block so it is ready to read or copy-paste.
2. **Key adjustments made:** a short bullet for each change that affects the meaning (and flagging any genuine ambiguity if one exists).
3. One short line at the end: `Reply "go" to proceed with this prompt, or tweak anything above.`
