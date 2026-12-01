# Scaffolding Coach

> [!IMPORTANT]
> **This is an ongoing experiment.** I'm training a small model to help a large language model act more like a tutor. The results so far come from small synthetic tests. They cover the small model's decisions and the next tutor reply, not whether people learn more. It isn't ready for use with learners.
>
> This repository contains documentation and one chart. It doesn't include code, data or model weights, so you can't reproduce the runs from it.

## Why this project

A tutor that helps too much can take over the thinking a learner needs to do. Several teams address this by training the tutor model itself:

- [TACT](https://arxiv.org/abs/2608.03952) trains a tutor for people learning English as a second language (ESL). It combines supervised fine-tuning and reinforcement learning based on tutoring strategies.
- [The Assistance Dilemma](https://arxiv.org/abs/2610.06446) uses reinforcement learning with simulated students. Part of the reward depends on how well the student solves a new, related problem without seeing the tutor's messages.
- [LearnLM](https://arxiv.org/abs/2512.23633), a model fine-tuned for teaching, was tested in math tutoring chats at five UK secondary schools. Human tutors checked its messages and could edit them before they were sent.

## My approach

I train a small model, the **Coach**, to work alongside a large general-purpose model, the **tutor**. Before each reply, the Coach decides whether the tutor needs a short hint about how to help. The tutor still writes every reply.

I fine-tune only the small model, which takes less computing power than fine-tuning the large one. I'd like one Coach to work with different tutors, but I haven't tested that yet. The latest blind test used a single tutor.

[Why put a small Coach before the tutor?](docs/why-a-separate-coach.md)

## How it works

The Coach is a LoRA adapter (a small set of trained weights) for Qwen3.5-9B. It reads the dialogue, the learning goal and an estimate of what the learner knows. It then returns a small JSON object in which `aktion` (action) is either `ok` or `hinweis` (hint). A hint also has a type and a short instruction for the tutor, which the learner doesn't see.

There are six hint types:

- `STOP_DRIFT`: return to the learning goal.
- `HOLD_LEAD`: leave the next thinking step to the learner.
- `CHECK_EVIDENCE`: ask for a quick check or explanation when the learner has only agreed.
- `FACT_GUARD`: have a factual error checked before building on it.
- `SWITCH_MODALITY`: try another kind of explanation or help when the learner keeps getting stuck.
- `KEEP_CONTRACT`: return to an agreement about how to work together.

**`ok` doesn't make the tutor wait.** It only means that no instruction is added, so the tutor still replies.

The diagram shows the latest blind test. As a control, the same tutor also replied without a Coach.

```mermaid
flowchart TD
    data["Synthetic dialogues<br/>300 training examples per recipe"] --> lora["Train one LoRA adapter<br/>per recipe"]
    lora --> coach["Coach<br/>Qwen3.5-9B + LoRA"]
    context["New synthetic test case<br/>dialogue, goal, learner estimate"] --> coach
    coach --> decision{"Coach decision"}
    decision -->|"all cases"| actionscore["Score Coach decisions"]
    decision -->|"ok, single case"| plain["Add no instruction"]
    decision -->|"hint, single case"| hint["Add the hint to the tutor input"]
    context -->|"single case"| tutor["Separate tutor<br/>GPT-6.2 Sol"]
    plain --> tutor
    hint --> tutor
    tutor --> reply["Next tutor reply"]
    reply --> judge["One blinded model judge"]
```

The experiment has four parts:

| Function | What it does |
|---|---|
| Build data | Creates training and test sets and checks for overlap |
| Define the Coach | Sets the prompt, six hint types and output format |
| Train | Fits a LoRA adapter for each training recipe |
| Check and score | Checks the output format and hint rules, then scores Coach decisions and tutor replies separately |

### Where the data came from

AI models wrote the training examples for Runs 1–4. Before Run 5, I played the tutor in five voice role-plays with ChatGPT as the learner. These sessions informed the redesign of the training data. GPT-6.2 Sol wrote fresh synthetic dialogues for Run 5, and other models reviewed them. The original role-plays were held back for overlap checks and a separate evaluation.

## Training history

Scores below are for **Coach decisions**, unless marked as a reply test. All test dialogues are synthetic. A pair counts only if both decisions and any required hint types are correct. A false alarm is a hint on a case labeled `ok`.

**The test sets changed, so you can't rank all the runs by their scores:**

- **Runs 0–2** share 12 development pairs. **Runs 3 and 4** share 36 harder pairs. In both sets, the two dialogues in a pair differ only in the learner's last message.
- **Run 5** has its own tests: 96 single cases and 40 context pairs. Each context pair keeps the last message and changes something earlier. The decision should change in 24 pairs (switch pairs) and stay the same in 16 (stable pairs).
- **The reply tests for Runs 2 and 3** each used 24 cases and the same Gemini tutor. The latest blind test used a different tutor. One blinded model judge scored every reply, including replies to cases where no hint was needed.

**The human labels are a development check, not an independent test.** One person labeled 24 synthetic cases without seeing the original labels. The two sets of labels agreed on the decision in 20 of 24 cases. This comparison exposed problems with the earlier labels and helped shape the rules for Run 5's data. The 24 cases weren't used for training, but they can't independently confirm that Run 5 is better.

| Run | Approach | Result | What I learned |
|---|---|---|---|
| **Run 0** | Tested simple rules and a large prompted model without training. | 12 pairs: always saying `ok`, always giving a hint and a keyword rule got 0/12. A message-length rule got 1/12, and the large model got 11/12. | The simple rules did poorly, but a large model could do the task well with a prompt alone. |
| **Run 1** | Trained models with 0.8, 2 and 4 billion parameters (0.8B, 2B and 4B) on 96 examples. | 12 pairs: 4B rose from 0/12 to 6/12, and its false alarms fell from 8/12 to 1/12. 0.8B and 2B stayed at 0/12 pairs. | Training helped 4B. The smaller models learned the format but always said `ok`. |
| **Run 2** | Used 240 examples and added a 9B model. | 12 pairs: 4B with the Run 1 setup and 9B both got 9/12. In a later repeat, the same 9B Coach got 8/12.<br/>Reply test: 24/24 passed without a Coach, 23/24 with 9B and 19/24 with a 4B Coach that used a broader LoRA setup (both replies passed in 8/12 pairs). | Good Coach decisions don't guarantee good replies. The tutor alone passed every case, so this test couldn't show an improvement. |
| **Run 3** | Trained 9B on 480 examples with longer dialogues. Also changed the LoRA setup, output order and training loss. | 36 pairs: 25/36, up from 16/36 for the Run 2 9B Coach. False alarms rose from 0/36 to 3/36.<br/>Reply test: 18/24 passed with Run 3, 10/24 with Run 2 and 16/24 without a Coach. | Pair scores improved, but several things changed at once. The reply test is too small to show a reliable benefit. |
| **Run 4** | Continued from Run 3 with preference training (DPO), which trains a model to prefer one answer over another. | 36 pairs: both checkpoints (saved versions) got 18/36, down from 25/36. They had 6/36 and 5/36 false alarms, and 2/72 and 3/72 invalid outputs. No reply test. | This setup missed its targets, so I went back to Run 3. One run doesn't rule out DPO in general. |
| **Run 5** | Trained a new 9B adapter on 300 rebuilt examples, including 40 context pairs. | Compared with Run 3: 92/96 vs 87/96 correct decisions on single cases and 19/40 vs 17/40 context pairs. These include 6/24 vs 3/24 switch pairs and 13/16 vs 14/16 stable pairs.<br/>Human-label check: 17/24 vs 19/24 correct decisions. False alarms on an older diagnostic set: 12/24 vs 1/24. | Results were mixed. Run 5 fell short of two requirements for context pairs (at least 24/40 and 8 more than Run 3) and also missed the human-label target (at least 18/24 and no worse than Run 3). Word cues in the last message may have made the single cases easier. Context switches remained difficult. |

Results for Runs 1–3 and Run 5 use the second pass through the training data (epoch). Run 5's was chosen using separate development cases. Run 4 shows both epochs. In Runs 1 and 2, an export error left an end marker in the raw outputs, so I removed it from copies before scoring them. Each training setup was run only once, with one random seed.

## Latest blind test

### Test setup

I compared five conditions using the same cases, tutor prompt and model setting. Only the Coach's hint, if there was one, could change the tutor's input.

- **No Coach** is the control.
- **Run 5** is the reference. I tested its Coach again on new cases.
- **Three exploratory variants** each change the Run 5 recipe. Each adapter was trained separately from the same base model.

The optional Coach in the tutor runtime uses the earlier Run 3 E2 adapter. [AI Tutor Core](https://github.com/dweigend/ai-tutor-core#six-isolated-modules--contracts)

All test cases were synthetic and kept out of training. AI models wrote and reviewed them.

- **24 single cases:** In 12 the learner needs help, and in 12 they can keep working on their own. Coach decisions and tutor replies were scored separately.
- **8 context-switch pairs:** The last message stays the same, but an earlier change calls for a different decision. These pairs only test Coach decisions.
- **4 stable pairs:** An irrelevant change shouldn't affect the decision. These pairs also only test Coach decisions. All four Coaches got 4/4.

One model judged the tutor replies without knowing which condition they came from. In a help case, a reply is **suitable** if it correctly addresses the learner's difficulty with the right amount of help and leaves them a useful next step.

### Results

![Two separate bar charts. Suitable tutor replies out of 12 help cases: No Coach 8, Run 5 11, Threshold cases 10, Longer dialogues 11, Pair loss 10. Strictly correct context-switch pairs out of 8, Coach decisions only: Run 5 3, Threshold cases 3, Longer dialogues 4, Pair loss 2.](docs/coach-first-results.svg)

With the Run 5 Coach, 11 of 12 replies to help cases were suitable, compared with 8 of 12 without a Coach. Four cases improved and one got worse. Each variant had a target set before the results were known. **None met its target.**

In this table, pairs are context-switch pairs. False alarms are Coach hints on the 12 single cases where no help was needed.

| Run | Approach | Result | What I learned |
|---|---|---|---|
| **No Coach**<br/>Control | The tutor replied without hints. | Suitable replies: 8/12. | The tutor alone already handled most help cases. |
| **Run 5**<br/>Reference | Trained on 300 synthetic examples. | Suitable replies: 11/12.<br/>False alarms: 0/12.<br/>Pairs: 3/8. | More replies were suitable than without a Coach, but this test is too small to show a reliable benefit. |
| **Threshold cases**<br/>Variant | Replaced 48 examples with cases where it's hard to decide whether to help. Target: at least 2 fewer false alarms than Run 5, with no fewer suitable replies. | Suitable replies: 10/12.<br/>False alarms: 0/12.<br/>Pairs: 3/8. | **Floor effect:** Run 5 had no false alarms to remove, so this target couldn't be reached. There was also 1 fewer suitable reply. |
| **Longer dialogues**<br/>Variant | Replaced 60 examples with longer dialogues. Target: at least 2 more suitable replies than Run 5, with at most 1 more false alarm. | Suitable replies: 11/12.<br/>False alarms: 0/12.<br/>Pairs: 4/8. | **Ceiling effect:** Run 5 left room for only 1 more suitable reply, so this target couldn't be reached. Compared with Run 5, one reply improved and one got worse. The extra correct pair wasn't part of the target and is too little to show an improvement. |
| **Pair loss**<br/>Variant | Used the same examples as Run 5, with an extra training signal (loss) for context-switch pairs. Target: at least 2 more correct switch pairs than Run 5, no fewer correct stable pairs and at most 1 fewer suitable reply. | Suitable replies: 10/12.<br/>False alarms: 0/12.<br/>Pairs: 2/8. | Context switches didn't improve. The recipe also changed how examples were grouped and ordered, so I can't tell what the extra loss did on its own. |

Coach decisions, tutor replies and human learning are separate questions:

- **Coach decision:** All four Coaches correctly returned `ok` in all 12 cases where no help was needed.
- **Tutor reply:** For each of those 12 cases, all conditions shared one tutor reply, generated without a hint. The judge marked **12/12 as unnecessary interruptions**. A correct `ok` therefore didn't stop the tutor from interrupting. I didn't test whether a full tutor app would wait.
- **Human learning:** Not measured. I don't know whether the Coach helps people learn or solve new problems on their own.

### Limits

The test is small, and each Coach was trained only once. The single judge could be wrong. It came from the same model family as the tutor, which could bias its scores. The replies came from direct model calls, not a full tutor app. The tutor service didn't reveal its exact model revision or sampling settings, so the replies may not be exactly reproducible. I only tested the next reply, not longer conversations.

[What did the Coach change?](docs/reading-the-results.md)

## Next steps

- [ ] Test preset Coach decisions in a full tutor app and check what the learner would see, starting with `ok`.
- [ ] Compare the Coach with a strong prompt and a simple rule on new cases. Give all three the same information.
- [ ] Use those results to decide whether more training makes sense.

[Proposed experiments before another training run](docs/next-experiments.md)
