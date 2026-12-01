# Why put a small Coach before the tutor?

Two learners are solving equations. Both say, “Let me try again.” One has just spotted their own sign error. The other has repeated the same error and asked for help finding it.

**What would an experienced tutor do in each case? How could a language model learn to do the same?**

An experienced tutor might give the first learner time to try again and ask the second a focused question about their last step. Temporary support that leaves the next thinking step to the learner is called *scaffolding*.

I test this idea with two models. The **Coach** reads the conversation and decides whether to suggest a way to help. The larger **tutor** model writes the reply, using the Coach’s private instruction when it receives one.

What learners do with help matters. In [Aleven and Koedinger’s classroom experiments](https://people.cs.vt.edu/~shaffer/CS6604/Papers/AlevenKoedinger2002.pdf), students who explained their geometry steps in tutoring software did better on new problems using the same ideas. These explanations were part of the exercises, so this doesn't show that any chat question helps. A [spreadsheet tutor by Mathan and Koedinger](https://pact.cs.cmu.edu/pubs/mathan%20koedinger%20ed%20psy%2005.pdf) let learners make plausible errors, then guided them in finding and fixing them. It did more than delay feedback.

Timing matters too. In a [small-group study by van de Pol and colleagues](https://doi.org/10.1007/s11251-015-9351-z), support closely matched to students' understanding led to higher achievement when groups had more time to work alone, after accounting for effort. When groups had less time to work alone, less closely matched support worked better. That doesn't tell a chat tutor how long to wait.

Among the AI tutors here, [DICE](https://arxiv.org/html/2610.04825v1) is closest to my approach. Before writing a reply, it chooses an action, which can be letting the student continue. It learns from simulations with and without help, and gave less unnecessary help in simulated sessions. My Coach's `ok` only meant "add no instruction", so the tutor still replied.

Other projects train the tutor itself. In a blinded study, learners rated [TACT](https://arxiv.org/html/2608.03952v1), an English tutor, above its base model. The ratings didn't measure what they could later do alone. [Scarlatos and colleagues](https://arxiv.org/html/2503.06424v1) trained a tutor on better- and worse-scoring replies. Scores combined a teaching rubric with how likely a simulated student was to answer correctly next. They didn't measure learning with real students.

I keep the tutor fixed to compare the same large model with and without the Coach's instructions. I'd like one Coach to work with several tutors, but haven't tested that or measured the total cost.

## From help to independent work

Scaffolding leaves the next thinking step to the learner and fades as they can do more on their own. The aim is transfer. Learners can compare cases, work out what principle they share and apply it to a problem they haven't seen before. To find out whether the Coach helps with transfer, I'd need to test whether real learners can solve new problems later without help. The simulated dialogues measure Coach decisions and tutor replies. [Schwartz and colleagues’ study on comparing cases](https://ece.northeastern.edu/edsnu/mcgruer/USC/PracticingVersusInventing2011-edu-103-4-759.pdf)

So far, I've trained the Coach to suggest moves for structured problems, like prompting the tutor to ask the learner to check a step. How to support open-ended creative work is still an open question. I'd give learners time to sketch their own ideas before the AI weighs in, then help them explore several possibilities before settling on one.
