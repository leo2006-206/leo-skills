---
name: hostile-review
description: Freeze a piece of work, have a fresh hostile reviewer break it, turn every fault into a permanent test, have it repaired by someone else, and look again. Use when the user asks for a hostile or adversarial review, before a release, or when new code can lose data or give wrong answers. Not for text, throwaway prototypes, or while features are still being added.
argument-hint: "[what to review] [light|full]"
disable-model-invocation: true
---

# Hostile review

Three code roles, never mixed where forbidden: the **author** wrote it, the **reviewer** breaks it, the **repairer** repairs it. You run the steps below.
If you wrote any of the code, you are the author too: you must not be the reviewer.
The repairer may be the author. The reviewer never repairs.

## Size

* **light** (default): one fresh subagent on a scratch branch or worktree, one round of repair, second look at the repairs only.
* **full**: before a release, for architectural or structural changes, or for code that stores, overwrites, or deletes data. Reviewer and repairer are sessions of their own, each with its own checkout.

Before a reviewer's or repairer's workspace closes, make sure its commits are on a named branch in the main repository.

Say which size you take and why, in one line.

## 1. Freeze and plan

* Write down a short plan (one crisp list, under 25 lines): what is new; **what must never happen**, worst first (A: data lost or wrong, or a check that says ok when it is not; B: crash, hang, wrong answer; C: misleads); limits for time, memory and data; what may not be touched.
* Before committing or starting a reviewer, show the range, any uncommitted files that will go in, the size and the plan, then wait for "go". If class A is not clear, ask about it in the same message.
* Commit. Name the exact range (`git diff A..B`). New wishes go on a list for later.
* Count the tests now.


## 2. Reviewer: a new agent that did not see how the code was made
Give it the plan, the range and this brief, never your opinion of the code:
> You wrote none of this. Your job is to break it. No claim is true because it is written in a comment, a commit or a document.
> - Prove every fault by running it, with the smallest case. Not run = "not confirmed".
> - Use your own inputs, not the author's: irregular, empty, huge, damaged, changed meanwhile, stopped halfway, two at once.
> - Read unchanged callers and consumers of anything changed, not just the diff.
> - Attack the tests on class A and B paths: take each safety line out and see whether a test fails.
> - For each fault write a test that fails today for this reason, one commit each. Do not repair anything.
> - Report the worst first: number, class, how to see it, expected, seen, test. Then: attacked and held; not confirmed; not looked at. Zero confirmed faults is a valid result—do not invent filler.

## 3. Sort

* Repeat all faults yourself. Do not silently drop any fault; if one fails to reproduce or tests the wrong thing, flag it to the user with what you saw.
* Decide each fault: repair, accept, or later. A "later" fault keeps its test, switched off, with the reason.
* Put to the user, in one message with your pick for each: disputed faults, changes of behaviour, format or promise, and risks for data. Nothing else.


## 4. Repair: not by the reviewer

* Worst first, one commit per fault. See the test fail before the repair and pass after it.
* Verify each fault against the code and spec before fixing; do not agree just because the reviewer flagged it. Never delete, skip or weaken a test. If a test asks for something wrong, stop and show the user the technical reason.
* Look for the same mistake in similar places.
* At the end run all tests. Fewer tests than before, or a test file that did not build, is a failure.


## 5. Second look

* The reviewer attacks only the repairs: take each one out and see its test fail.
* A new fault of class A: one more round. After two rounds stop and tell the user: the design may be wrong, not the code.


## 6. Close

* One table in the project: fault, class, test, repair, "seen to fail without it".
* Write down what nobody tested.
* If people will see the result, give the user three things to try by hand, at most 10 minutes.
* Tell the user in at most 20 lines: the worst faults, what held, what is open, one question.


The table and the tests are permanent. Only the user may drop one.
