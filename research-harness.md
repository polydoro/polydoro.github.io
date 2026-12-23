---
layout: article
title: "The research harness skill"
kicker: "Independent research · December 2026"
permalink: /research-harness/
---

*The skill behind the article "An AI research harness for real-world problems".*

*Disclaimer: this is a personal project. It is not related to my employer, which bears no responsibility for it. The views and conclusions, and any errors, are my own. They do not represent my employer's investment views and are not investment recommendations.*

A research harness organizes a search for explanations. AI agents propose explanations as runnable models. A program the agents cannot influence scores each one on data they never see. A shared notebook carries every idea forward, so each new turn can build on, combine or contest what came before. It is meant for questions whose answer cannot be verified on the spot, where a model can still be scored against data held back.

I have turned the harness into a skill you can download: add it, fill in the harness card, and run it.

**[Download the skill (.zip)](https://polydoro.github.io/downloads/research-harness.zip)**

## What is inside

- `SKILL.md` — the method: the four rules, how to run a campaign, how to keep it honest.
- `CARD.md` — the harness card: the question, the target, the scoring rule and the budget, all fixed before the first turn.
- `SUBMISSION.md` — what a submission is, and the contract for the deterministic evaluator.
- `EXPLORER.md` and `EXPLOITER.md` — the briefs for the two researcher roles: one tries something new each turn, the other builds on what already worked.
- `BASELINE-AND-FAMILIES.md` — the seed baseline and the criterion for grouping results into families of explanations.
- `example-card.md` — a filled card on a small toy problem.

## The four rules

1. **Separate evaluator.** A deterministic program, not an agent, scores each submission. Same input, same score, every time.
2. **Ranks only.** Agents see the ordinal ranking, never scores, errors or the held-out data.
3. **Note before rank.** Each submission carries its reasoning, recorded before its rank is known.
4. **The orchestrator cannot steer.** It relays each turn's packet unchanged and adds nothing of its own.
