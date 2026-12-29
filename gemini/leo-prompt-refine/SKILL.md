---
name: leo-prompt-refine
description: >-
  Lightly rephrases and structures a rough user prompt into a clean, accurate engineering terms
  prompt with a brief list of adjustments, then waits before acting. Use when invoked via
  /leo-prompt-refine or when the user asks to refine or rephrase their prompt before proceeding.
  Do NOT execute tasks, run commands, edit files, or create planning artifacts on this turn.
---

# Prompt Refine (Light Gate)

## Stop Rule
On this turn, do NOT run terminal commands, edit workspace files, or create/update planning artifacts (`architecture.md`, `implementation_plan.md`, task lists). Only refine the user's prompt and wait.

## Input
Work directly from the user's rough prompt. Use existing conversation history automatically if present.

## How to Refine
Keep the rewrite lightweight and match the natural shape of the user's message:
- Fix typos and replace vague shorthand with accurate engineering terms while keeping the user's exact intent.
- Structure the prompt cleanly (front-load global constraints, align answers clearly to any open questions, and end with a crisp next step).
- Clarify implied exclusions or scope boundaries without inventing new requirements.
- Keep the tone direct and concise.

## Output Format
1. A single fenced `markdown` code block containing the refined prompt.
2. **Key adjustments made:** a short bullet for each change that affects the meaning (and flagging any genuine ambiguity if one exists).
3. End with: `Reply "go" to run with this prompt, or edit anything above.`
