# What to test before training again

My first follow-up training tests didn't bring the improvements I'd hoped for. When learners needed help, the tutor gave 8 of 12 suitable replies without a Coach and 11 with Run 5, my reference Coach. That's a cautious positive signal from a small, synthetic test. None of the three new training recipes met its target.

- **Threshold cases.** The target was two fewer unnecessary hints. Run 5 had already given none.
- **Longer dialogues.** The target was two more suitable replies. Run 5 had 11 of 12, leaving room for only one more.
- **Pair loss.** This recipe missed a target it could have reached. It added a training signal for paired examples and changed how those examples were grouped and ordered. The effect of the added signal remains open and would take a separate test to isolate.

Whether further training could help remains an open question.

The test also forced a tutor reply in all 12 cases where the Coach correctly chose `ok`. Coach training can't fix that. The test ran outside the full app, so I'd first check whether the app can carry out each decision, including waiting. That won't show whether the Coach decides well. Run 5 got both decisions and any required hint types right in only 3 of 8 pairs where different earlier context should change the decision. I don't know whether a strong prompt or simple rule would do better, so I'd next compare them fairly on fresh cases. Then I'd decide whether any remaining errors justify more training.

## 1. Check what the learner sees

I'd replay saved conversations through the full tutor app, using preset actions and fixed replies instead of live models.

`ok` only means "add no instruction", so waiting needs its own action. After a wait, the app should show no tutor message, then resume exactly once when the learner next sends something. For a question or hint, the visible message should match the action. I'd fix any mismatches first.

## 2. Compare simpler options

I'd compare four setups:

- the Run 5 Coach (the current reference)
- its base model without my training, using a strong prompt
- a simple, explicit rule
- the tutor without a Coach, to see if the others change its visible replies

All four would use the same tutor. The first three would get the same context and possible decisions, handled the same way by the app. The first two would each get the same computing budget. I'd tune on development cases, then freeze every setup before the final test. I'd score decisions and visible replies separately.

A strong prompt is a serious alternative. [Lee and colleagues](https://arxiv.org/abs/2605.27088) optimized prompts for math tutors without training the models. Each method's best setup beat the strongest trained baseline on an automated overall score. The students were simulated, and different benchmarks limit the comparison.

Averages can hide specific mistakes. [CheckList](https://aclanthology.org/2020.acl-main.442/) uses targeted tests to find them. I'd keep the learner's last message the same but change whether they found their own error. That should change the decision. Changing only their name shouldn't.

Before tuning or further training, I'd set aside new **task families** (a task and all its variants), so test tasks aren't near copies of earlier ones. [Mirzadeh and colleagues](https://arxiv.org/abs/2410.05229) found that models' math results varied across versions of the same problem. They didn't study tutoring. Keeping families separate is how I'd apply that lesson.

## 3. Decide whether to train

I'd train again only if the same decision error keeps appearing and training could address it. I'd first set a target that Run 5 leaves room to reach. If a prompt or rule already works, I can stop there.

A second tutor needs a separate study. So does human learning, tested with a new task that people solve without help.
