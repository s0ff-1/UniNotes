___

##### IUM — CHAPTER 5: EVALUATION I — OBSERVATIONAL METHODS

Evaluation checks whether a design actually works for users. This chapter covers **when** to evaluate, **who** participates, **where** evaluation happens, and the **observational methods** used to collect qualitative evidence.

###### WHAT EVALUATION IS:

> [!example] DEFINITION: EVALUATION (DIX)
>Evaluation:
>- requires an **artifact**: a simulation, a prototype or a full implementation;
>- tests the **usability and functionality** of the system;
>- occurs in the **laboratory**, in the **field**, and/or in collaboration with users;
>- evaluates **both design and implementation**;
>- should be considered at **all stages of the design life cycle**.

**Goals of evaluation**

- Assess the **extent of system functionality**.
- Assess the **effect of the interface on the user**.
- **Identify specific problems**.

###### WHO EVALUATES: PARTICIPANTS AND TASK SCRIPTS:

Participants in an evaluation should be:

- **representative of the users**;
- **homogeneous** — similar experience among them;
- **knowledgeable** about that type of system and about the domain.

> [!info] HOW MANY USERS?
>**J. Nielsen suggests at least 3–5 users.**

> [!example] DEFINITION: TEST (OR TASK) SCRIPT
>A **test script** describes a **potentially real situation** in which the evaluation participants identify themselves. It makes it possible to identify **users, actions, tools to use and contexts**. The **tasks** described in the script are the individual assignments the participants are asked to perform.
>It is also possible to perform **free-use** evaluations without tasks — but **not in this course's project**.

###### LAB vs FIELD:

Evaluation styles are **laboratory (lab)** and **field**.

| | Laboratory | Field |
|---|---|---|
| **Advantages** | Specialist equipment available; uninterrupted environment | Natural environment; context retained (though observation may alter it); longitudinal studies possible |
| **Disadvantages** | Lack of context; difficult to observe several users cooperating | Distractions; noise |
| **Appropriate when** | The system location is dangerous or impractical | Context is crucial, or for longitudinal studies |

###### OBSERVATIONAL METHODS:

The observational methods covered are: **Think Aloud**, **Cooperative evaluation**, **Protocol analysis**, **Post-task walkthroughs**.

**Think Aloud**

The user is **observed while performing a task** and is asked to **describe what they are doing and why**, what they think is happening, etc.

> [!info] THINK ALOUD — PROS AND CONS
>**+** Simplicity: requires little expertise.
>**+** Can provide useful insight.
>**+** Can show how the system is **actually used**.
>**−** Subjective.
>**−** Selective.
>**−** The act of describing **may alter task performance**.

**Cooperative evaluation**

A **variation of Think Aloud**: the user **collaborates** in the evaluation, and **both user and evaluator can ask each other questions throughout**.

Additional advantages:

- **Less constrained and easier to use.**
- The user is **encouraged to criticise** the system.
- **Clarification is possible.**

**Protocol analysis**

A **protocol** is a **recording of the evaluation session**. Recording media have different trade-offs:

| Medium | Trade-off |
|---|---|
| **Paper and pencil** | Cheap; limited to writing speed |
| **Audio** | Good for Think Aloud; difficult to match with other protocols |
| **Video** | Accurate and realistic; needs special equipment; **obtrusive** |
| **Computer logging** | Automatic and unobtrusive; **large amounts of data difficult to analyse** |
| **User notebooks** | Coarse and subjective; useful insights; good for **longitudinal studies** |

In practice, media are **mixed**. Audio/video transcription is **difficult and requires skill**; some automatic support tools exist.

**Post-task walkthroughs**

The **transcript is played back to the participant for comment**.

- **Immediate** → fresh in mind.
- **Delayed** → the evaluator has time to identify questions.
- Useful to identify **reasons for actions** and **alternatives considered**.
- **Necessary** in cases where Think Aloud is not possible.

###### SUBJECTIVITY AND QUALITATIVE DATA:

These methods are **subjective**:

- they depend on the **knowledge and skills of the evaluator**;
- the evaluator must **recognise problems** and **understand what the user is doing**;
- **evaluator bias** can be attenuated by using **multiple evaluators**;
- the **user's response is also subjective**.

**Qualitative measures**

- The measures produced by these methods are **non-numerical**.
- They can reveal **details that numerical measures cannot determine**.
- Generally, **subjective methods lead to qualitative measures**.

###### ETHICS:

- **Anonymous tests**: anonymous IDs and **aggregated information**.
- **Rewards** for participants.
- Reference: the university's **ethics committee** for transdisciplinary research.

___

###### QUICK RECALL

| Item | Answer |
|---|---|
| Evaluation requires | An artifact: simulation, prototype or implementation |
| Three goals | Functionality, effect on user, identify problems |
| Participants | Representative, homogeneous, knowledgeable |
| Nielsen's number | At least 3–5 users |
| Test script | Potentially real situation + tasks, users, tools, contexts |
| Lab pros | Equipment, uninterrupted environment |
| Lab cons | Lack of context, hard to observe cooperation |
| Field pros | Natural environment, context, longitudinal |
| Field cons | Distractions, noise |
| Think Aloud | User describes what/why while performing |
| Cooperative evaluation | User collaborates; both sides ask questions |
| Protocol | Recording of the evaluation session |
| Video | Accurate but obtrusive |
| Computer logging | Unobtrusive but large data |
| Post-task walkthrough | Transcript played back for comment |
| Evaluator bias | Attenuated by multiple evaluators |
| Ethics | Anonymity, aggregated data, rewards |

___

###### EXAM TRAPS

> [!warning] WATCH OUT
>- **Think Aloud** can **alter performance** — that is a limitation, not an advantage.
>- **Cooperative evaluation** is the variant where the **user can ask questions**, not just talk.
>- **Post-task walkthrough** is *not* Think Aloud: the transcript is replayed **after** the task.
>- **Video** is accurate but **obtrusive**; **computer logging** is unobtrusive but produces **too much data**.
>- **Subjective methods produce qualitative data**, not quantitative.
>- **Evaluation is not only final testing**: it belongs to **all stages** of the design life cycle.