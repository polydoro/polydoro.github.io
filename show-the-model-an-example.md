---
layout: article
title: "Show the model an example. It beats telling it to think harder."
kicker: "Independent research · November 2026"
permalink: /show-the-model-an-example/
---

*Disclaimer: this is a personal project. It is not related to my employer, which bears no responsibility for it. The views, and any errors, are my own.*

Most AI comparisons ask which model is best. I asked a different question: for a given amount of time, which way of running a model gives the best work?

I took 16 tasks from my own work as a euro-area economist. I ran each one with nine AI models and five methods, which gave 720 deliveries. A delivery is the set of charts, tables and text the model hands back. I scored every delivery out of 100, with an independent automated judge plus checks in code, and timed every run. Then I looked at the efficient frontier: the best score you can get for each amount of time.

In short:

- Giving the model worked examples was the best value: near-top scores in little time.
- Across the 16 tasks, turning the effort setting up (the "thinking" or "reasoning" level many AI tools let you set) gave no measurable gain over examples, and it took about 60% longer.
- Asking the model to review its work never reached the frontier across the 16 tasks.
- The model still sets the level. Examples are the cheapest step up from there.


<figure>
<img src="/assets/frontier-en.svg" alt="Chart: the efficient frontier of score against time for the five methods. Worked examples hold four of the six frontier points, reaching 93.6 out of 100 in a median of 5.6 minutes per task.">
<details><summary>View the six frontier results</summary>
<table><thead><tr><th>Model and method</th><th>Minutes</th><th>Score</th></tr></thead>
<tbody><tr><td>GPT-6 Luna · low effort</td><td>1.6</td><td>66.7</td></tr>
<tr><td>Sonnet 5.5 · examples</td><td>1.8</td><td>78.6</td></tr>
<tr><td>Opus 5.5 · examples</td><td>2.1</td><td>87.0</td></tr>
<tr><td>GPT-6 Astra · examples</td><td>4.3</td><td>87.6</td></tr>
<tr><td>Fable 5.1 · examples</td><td>5.6</td><td>93.6</td></tr>
<tr><td>GPT-6 Astra · high effort</td><td>9.0</td><td>94.0</td></tr></tbody></table></details>
</figure>


The method, the scoring code and all 720 scores are public at [https://github.com/polydoro/macro-agent-bench](https://github.com/polydoro/macro-agent-bench).

## Why test on your own tasks

Public benchmarks measure what is easy to measure at scale: coding puzzles, maths, multiple-choice exams. My work is different. A typical task is to pull the latest German industrial production release, get the seasonal adjustment right, chart two years of history and write a few paragraphs on what changed. The failures are mundane but costly: an old vintage of the data, the wrong component, a series adjusted twice, a chart missing the number the reader needs. None of that appears on a leaderboard.

The tasks:

- **Eleven simple ones:** data releases I cover, such as German factory orders, Italian inflation, UK monthly GDP and the euro-area Bank Lending Survey.
- **Five complex questions:**
  - Is German industry recovering?
  - How strong is euro-area household consumption?
  - What is the euro-area GDP nowcast?
  - Are first estimates of German GDP revised up?
  - How much has energy affected euro-area core inflation?

Each task asks for charts, tables and a short written answer from official sources only.

## Five ways to run the same model

Every model ran every task in five ways:

1. **Low effort:** the default, with the setting that controls how long the model thinks set to low.
2. **High effort:** the same request, with that setting on high.
3. **With examples:** low effort, plus two worked examples of good work on a similar task.
4. **Self-review:** the model reviews its own low-effort delivery and revises it.
5. **External review:** a fixed reviewer model, running at high effort, reviews the low-effort delivery, and the original model revises it at low effort.

**What a worked example looks like.** The examples come from my day-to-day work. I built them over time with earlier AI models and kept refining them, so they are something I already had, not something written for this test. They make up a library of 16, 14 of them from my own work. Each task was given two examples from that library, from the same kind of work but on a different country or indicator, so they show the form and not the answer. For the German industrial production task, the two were Swedish household consumption and Spanish industrial turnover.

An example is four small files: a one-line request, the finished chart, a note of about a paragraph on how to build and read it, and a short list of the source charts it came from. The note is practical. The Spanish one says, in short: show the level first, then the annual and three-month rates in the same panel, and remember that turnover can reflect prices, so do not call it production volume. The repository has a real example, the Spanish one, exactly as the models received it: [https://github.com/polydoro/macro-agent-bench/tree/main/examples/es-industrial-turnover](https://github.com/polydoro/macro-agent-bench/tree/main/examples/es-industrial-turnover)

The nine models came from four labs. Each ran as an agent that can download data, write code and produce files. Time is minutes to completion. For the two review methods, it includes the first run plus the review.

## The frontier

This is the chart from the top again, now with the two top results marked. It shows score against time: higher is better and left is faster. Each coloured line joins the best results of one method. The grey line is the efficient frontier across all methods.


<figure>
<img src="/assets/frontier-annotated-en.svg" alt="The frontier chart with the two top results marked: worked examples at 93.6 points in 5.6 minutes and high effort at 94.0 points in 9.0 minutes.">
</figure>


**1. Test methods, not just models.** The frontier is made of methods.

- From about 2 to 6 minutes per task, every point on it is a run with worked examples.
- Low effort holds only the very cheapest point.
- High effort holds only the very top.
- Neither review method appears anywhere.

**2. Worked examples are the best value.**

- They hold four of the six frontier points and reach 93.6 out of 100 in a median 5.6 minutes.
- They cost almost no extra running time over low effort.
- They stay on the frontier when the set of tasks is redrawn at random (99–100% of the time).
- The gain is not uniform. Some models improve a lot and two of the nine get worse, so examples are something to test, not to assume.

**3. Across the 16 tasks, more effort did not earn its extra time.**

- High effort's top point (94.0 at 9.0 minutes) looks like the best result on the chart, but it is the same score as examples within the uncertainty. On the same tasks the difference is +0.4 points, with a 90% interval of −1.0 to +1.8. It arrives 3.4 minutes later, about 60% more time.
- The two top points are different models. With the model held fixed, high effort scored higher than examples for six of the nine, usually at more than twice the time. What examples win is the score for the time spent.
- The exception is the simple tasks taken alone, where high effort wins: 96.3 against 93.4 (90% interval for the difference: +0.5 to +5.4).
- It is also the method that fails most often: 16 of 144 runs produced nothing, mostly because they hit the time limit, against 3 for low effort. The frontier hides this, because it only shows each method's best models.

**4. Examples beat review on both score and time.**

- Every self-review and external-review point sits below the examples line. They score 1 to 7 points lower at the same time, or reach the same score 1.4 to 8.6 minutes later. That holds even though the external reviewer ran at high effort.
- The exception is the five complex questions, where self-review does reach the frontier.
- Each line shows a method's best models, not every model. And review was applied only to the low-effort output, so review on top of examples was not tested.

**5. How it was measured matters as much as what was measured.** With 16 tasks, steps of less than about two points along the frontier are within noise. A frontier is only as good as the scores behind it, so the last section says how they were produced.

**And the models?** The method decides whether you are on the frontier, and the model decides where on it. The four example points on the frontier are four different models, each the best choice for a different time budget. From the cheapest point on the frontier to the top, the score rises by 27 points. About 85% of that rise comes from moving to a stronger model, and about 15% from changing method, almost all of it in the first step from low effort to examples. So the model sets the level. The method is what puts you on the efficient frontier, and it is the part most comparisons leave out.


<figure>
<img src="/assets/model-ranking-en.svg" alt="Average score by model: each model averaged over low effort, examples and high effort, with 90% intervals and the range of ranks it could hold.">
</figure>


The second chart averages each model over three of the methods: low effort, examples and high effort. So a model's place here is its average over those three, not its best result. The broad picture is a familiar one: the models at the very top and at the bottom of public rankings are at the top and at the bottom here too, and the top three are too close to separate. The order in between differs, as it does from one public ranking to another. A ranking tells you which model to pick. The frontier tells you how to run the one you have.

**What I would do with this:**

- Before reaching for high effort, give the model two short examples of good work on a similar task. Your past good outputs are the place to start.
- Test it on your own tasks and your own model, because two of the nine models scored lower with examples.
- High effort was worth the wait only on the simple tasks, where it added about 3 points for about 4 more minutes, and only with models that reliably finish.

## How it was judged, and whether the judge holds

**What I would tell anyone evaluating on their own tasks:**

- Ask the judge closed questions, not for an overall grade.
- Check numbers in code, against the data the model actually used.
- Use a judge from outside the pool you are testing.
- Validate it against your own labels before trusting it.
- Measure its noise.
- Report uncertainty on the frontier itself.

**The scoring.** Each delivery is worth 100 points. On the simple tasks, 60 come from closed questions about the charts (right series, right transformation, required period covered, readable), 30 from numbers checked in code against the official data that run downloaded, and 10 from whether those numbers are printed where a reader can see them. On the complex questions, half is the method and half is the result, checked against an answer I set in advance or, for the nowcast, against Eurostat's flash estimate.

**The judge.** I wanted the same delivery to get the same score every time. So the closed questions go to Jev, a decision model from TypeSafe that can only pick one of the options I define, and everything else is code. It is also not one of the nine models tested, and it does not come from any of their labs.

**Does it hold?** Asked the same question three times, word for word, it changed 2.1% of its answers, all on close calls. I also graded 15 deliveries myself, blind, 265 questions in all. Cohen's κ, which corrects for agreement by chance and equals 1 for perfect agreement, was 0.79 (95% interval 0.59 to 0.93). That comparison caught one real flaw: the judge gave credit for numbers that a chart did not actually print. A second, blind pass fixed it, and the frontier did not change.

## Limits

This is a small study: 16 tasks, one run per model, task and method, and only five complex questions. Each method's line shows its best models, and review started from the low-effort run. The examples were made with earlier AI models, and I did not test whether that favours any lab's models. Above all, these are my tasks. Yours could give a different frontier, and that is the point: test on your own work.

The method, the rubrics, the scoring code, the answer keys, the judge checks and the scores for all 720 runs are here: [https://github.com/polydoro/macro-agent-bench](https://github.com/polydoro/macro-agent-bench). The raw model outputs are not included, and of my worked examples only the Spanish one is.

Try it on your own work, and let me know which method wins for you. Or just tell me: do you give your model instructions or examples?
