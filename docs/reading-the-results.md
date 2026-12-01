# What did the Coach change?

A good Coach decision doesn't guarantee a good tutor reply, or that anyone learns. The [latest blind test](../README.md#latest-blind-test) covered only decisions and replies. The runnable v5 benchmark suite and the published v4.5 study are separate evaluations of tutor behavior. [AI Tutor Bench](https://github.com/dweigend/ai-tutor-bench#repository-contents)

## When the learner needed help

My reference Coach comes from **Run 5**, the fifth training run. I compared the same tutor with and without it on 12 synthetic (AI-written) dialogues where the learner needed help. A reply was **suitable** if it correctly addressed the difficulty, gave the right amount of help and left the learner a useful thinking step.

Without a Coach, 8 of 12 replies were suitable. With Run 5, 11 were. Compared case by case, four became suitable and one no longer was. That's too few cases to show a reliable benefit.

One AI model judged the replies without knowing which setup produced them. No people repeated the scoring. The judge and tutor shared a model family, which could bias the scores. In general chat evaluations, [Zheng and colleagues](https://proceedings.neurips.cc/paper_files/paper/2023/file/91f18a1287b398d378ef22505bf41832-Paper-Datasets_and_Benchmarks.pdf) found that the order or length of answers can sway some model judges. I don't know whether that happened here.

When [Scarlatos and colleagues](https://aclanthology.org/2026.acl-long.1960/) compared simulated students with real math tutoring dialogues, even trained simulations matched them only to a limited extent. My synthetic cases may also miss how real people ask for help or get stuck.

## When the learner could keep working

In 12 other synthetic cases, the learner could continue alone. Run 5 and three variants of its training recipe all correctly chose `ok` every time. But the test always required a tutor reply. In each case, all setups shared the same reply, and the judge marked all 12 as unnecessary interruptions. So these ratings can't compare the setups or show how a person would feel.

Each variant had a target set before the results were known. None met it. Earlier runs used different tests, so their scores can't be ranked against these.

## What about learning?

In [Bastani and colleagues’ high school math experiment](https://doi.org/10.1073/pnas.2422633122), students using a general GPT chat interface did better during practice. On a later test without AI, they did worse than students in the group that practiced without AI. A version designed to protect learning largely reduced that harm. No learners took part in my Coach tests.
