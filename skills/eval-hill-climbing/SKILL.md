---
name: eval-hill-climbing
description: Builds a trustworthy eval and hill-climbs its score (prompt, model, effort, cost, latency) without making real-world results worse. Use when creating an eval or LLM-as-judge rubric, comparing prompts or models, tuning an agent, cutting cost or latency, or when a score went up but outputs feel worse.
license: MIT
metadata:
  author: MatteoSchifano
  version: "1.0.0"
---

# Eval hill climbing

An eval is an automated test over a set of inputs: the system answers each input, a separate grader (code or a model with a checklist) scores the answer, and the score is the share of checks passed. An eval is a **proxy** for production. Hill climbing improves the proxy, not reality, so the job is to keep the proxy close to reality while you climb.

## When to use

- Building an eval, a test set or an LLM-as-judge rubric for a prompt, an agent, a skill or a pipeline.
- Changing a prompt, model, reasoning effort or tool setup and deciding whether to keep the change.
- Cutting cost or latency without losing quality.
- A score went up but real outputs look worse.

## Before you climb: the five fixes

1. **Clear criteria.** Replace vague checks such as "complete and helpful" (graders reward length) with checks a reader can verify, for example "the first sentence answers what the user asked". Read a sample of graded answers and look for grades you disagree with; rewrite those checks.
2. **Real inputs.** Do not invent inputs from FAQs or imagination: they only cover the happy path. Take them from production (chats, requests, tickets, past runs) with personal data removed, so edge cases get in.
3. **Measure the noise.** The system and the grader are models, so the score moves with no change at all. Run the same eval 3-5 times and record the gap between min and max. A change counts only if it improves the score by more than that gap.
4. **No overfitting.** Split the inputs at random into train and test, once, and keep the split fixed. Whoever edits the system reads only train; every change is measured on both. Keep it only if train **and** test both rise by more than the noise. Example: adding answer examples that lift only train → revert.
5. **One goal, floors for the rest.** Each climb has exactly one objective (quality, cost or latency). Every other metric gets a floor = current value minus noise (test 85, noise 4 → floor 81). A change that drops below any floor is reverted, even if it improves the objective.

## The climbing loop

Each round:

1. Read the answers that fail a check (train only).
2. Change **one** thing: prompt, model, effort, tools, examples.
3. Re-run the eval on train and test.
4. Keep the change only if it passes fixes 3-5; otherwise revert it.
5. Log the round: change, scores, noise, kept or reverted. Use [references/run-log.md](references/run-log.md).

## Final check

Before declaring victory, read a handful of real answers by hand (especially the cases that matter most) next to the starting version. If the score went up but the answers are worse, the proxy is wrong: go back to fix 1.

## Works for anything you can measure

Agent prompts, model-graded images, reports, page load times, cost per request.
