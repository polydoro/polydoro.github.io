---
layout: research
title: "Show the model an example. It beats telling it to think harder."
permalink: /research/ai-evaluation/
publication_order: 1
summary: "An empirical evaluation of how worked examples, reasoning effort and review affect AI performance on macroeconomic research tasks."
figure: /assets/research/ai-evaluation/frontier-en.png
figure_alt: "Score versus median completion time for nine AI models and five research methods, with the efficient frontier."
figure_caption: "Each point represents a model and method. Score is the mean over 16 tasks; time is the median minutes per task. Runs with no delivery receive zero."
figure_source: https://github.com/polydoro/macro-agent-bench/blob/main/results/frontier-en.png
linkedin: https://www.linkedin.com/pulse/show-model-example-beats-telling-think-harder-angelo-polydoro-fyj3f/
repository: https://github.com/polydoro/macro-agent-bench
---

## Research question

For a given amount of time, which way of running an AI model produces the best economic research?

## Experimental design

The benchmark compares nine AI models on 16 macroeconomic tasks using five methods: low effort, high effort, worked examples, self-review and external review. The 720 runs were timed and scored out of 100 using an independent automated judge and numerical checks against official statistics.

## Main findings

- Worked examples account for four of the six points on the overall efficient frontier. The best examples configuration scores 93.6 in a median 5.6 minutes per task.
- The best high-effort configuration scores 94.0 in 9.0 minutes. Across all tasks, its 0.4-point advantage over examples is not statistically distinguishable from zero (90% paired bootstrap interval: −1.0 to +1.8).
- Neither review method reaches the all-task frontier, although self-review reaches the frontier on complex tasks alone.
- Judge agreement with blind human labels was measured at Cohen's κ = 0.79; a blind recheck corrected a numerical legibility bias.

## Limitations and reproducibility

The benchmark covers 16 tasks, with one run per model–task–method combination. Review was applied to low-effort outputs, not to outputs produced with worked examples. The public repository includes the scores, scoring methodology, analysis code and a worked example, but not the raw agent runs.

See the [public methodology and results](https://github.com/polydoro/macro-agent-bench) and [limitations](https://github.com/polydoro/macro-agent-bench/blob/main/docs/limitations.md).

*Disclaimer: this is a personal project. It is not related to my employer, which bears no responsibility for it. The views, and any errors, are my own.*
