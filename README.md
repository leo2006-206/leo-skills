# leo-skills

My agent skills, in one version for Claude Code (`claude/`) and one for Gemini / Antigravity (`gemini/`).

## What each skill solves

| Skill | Problem | How it solves it |
|---|---|---|
| **prompt-refine** | A rough prompt is easy to misread, and the agent may start work on the wrong reading. | Rewrites the prompt in clear technical wording without adding requirements, lists the changes that affect meaning, then waits for "go". |
| **100x-refine** | "Make it much faster or cheaper" is too vague: no metric, no resource limit, no link to the real code. | Takes a light read-only look at the project and produces a first-principles optimization prompt with a target, constraints and real files, then waits. |
| **hostile-review** | An author reviewing their own work tends to miss faults, and a fix without a test can quietly break again. | Shows you the plan and waits for your go, freezes the work, has a fresh reviewer break it, turns each fault into a permanent test, has someone other than the reviewer repair it, then looks again. |

## Install

Copy the skill folders you want:

| Tool | From | To |
|---|---|---|
| Claude Code | `claude/<skill>/` | `~/.claude/skills/<skill>/` |
| Antigravity (`agy`) | `gemini/<skill>/` | `~/.gemini/config/skills/<skill>/` |

## Names

| Claude Code | Antigravity |
|---|---|
| `/prompt-refine` | `/leo-prompt-refine` |
| `/100x-refine` | `/leo-100x-refine` |
| `/hostile-review` | `/leo-hostile-review` |

In Claude Code, `100x-refine` and `hostile-review` run only when you call them by name. Antigravity's `leo-hostile-review` asks the same in its description, which is an instruction to the agent and not an enforced block.
