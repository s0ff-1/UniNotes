___

##### IUM — CHAPTER 7: EVALUATION III — EXPERT-BASED

Expert-based evaluation replaces users with **experts** who inspect a design against known principles. It is cheap and can be used at every stage, but it checks **adherence to principles**, not real use.

###### WHY EVALUATE WITH EXPERTS:

- Evaluate **frequently during development**: the later an error is found, the **more expensive** it is to fix.
- Involving users in **every** evaluation is **expensive**.
- One or more **experts** evaluate the impact of a design on the **"typical user"**, to find aspects that may cause difficulty because they **violate known cognitive principles** or **ignore accepted empirical results**.

| Advantages | Disadvantages |
|---|---|
| **Cheap** | They do **not evaluate real use** of the system |
| Usable in **all phases** of design and development | They only check **adherence to known principles** |

The four expert-based methods are: **cognitive walkthrough**, **heuristic evaluation**, **model-based evaluation**, **review-based evaluation**.

###### COGNITIVE WALKTHROUGH:

> [!example] DEFINITION: COGNITIVE WALKTHROUGH
>Proposed by **Polson et al., 1992**. It evaluates a design on **how well it supports the user in learning a task** — how **easy it is to learn**. It is usually performed by an **expert in cognitive psychology**, who **"walks through"** the design to identify potential problems using **psychological principles**.

To perform a cognitive walkthrough you need: the **system specifications** (how the interface is made and works), a **task description**, a **description of the typical user**, and the **sequence of steps** that make up the task.

For **each step**, the expert answers three questions:

1. **Will the user know which action to perform?** Does the flow suggest what must be done to continue the task?
2. **Will the user see that the action is available?** Is the button or widget visible?
3. **Will the user associate and interpret the system's response correctly?** Does the feedback tell them whether the action was right or wrong?

The expert records **all problems and their severity** on a form.

> [!info] ZOOM EXAMPLE — SHARING THE SCREEN
>Goal: an **host** wants to let **all participants** share their screen during a Zoom call.
>- **Step 1 — click the small up-arrow above "Share Screen"**: many users may not realise that the arrow hides advanced settings; the arrow is not clearly visible.
>- **Step 2 — open "Advanced Sharing Options"**: the label is vague and the entry is small and low in the menu, so many users may not notice it.
>- **Step 3 — choose "All Participants"**: the option is clear once reached, but the default is "Only Host" and nothing warns the host to change it.
>The walkthrough turns each problem into a design fix (more visible arrow, clearer label, explicit warning).

###### HEURISTIC EVALUATION:

> [!example] DEFINITION: HEURISTIC
>A **heuristic** is a **guideline**, a **general principle**, or a **simple and efficient practical rule**, used to **guide design decisions** or to **criticise decisions already made**.

**J. Nielsen and R. Molich (1994)** proposed **10 heuristics** for discovering usability problems in interactive systems. In a heuristic evaluation, the evaluator examines the design to see whether it **violates one or more heuristics**, and for each violation reports the **severity** of the problem.

**The ten Nielsen heuristics**

1. **Visibility of system status**
2. **Match between the system and the real world**
3. **User freedom and control**
4. **Consistency and standards**
5. **Error prevention**
6. **Recognition rather than recall**
7. **Flexibility and efficiency of use**
8. **Minimalist and aesthetic design**
9. **Help users recognise, diagnose and correct errors**
10. **Help and documentation**

> [!info] ZOOM EXAMPLE — ONE VIOLATION PER HEURISTIC
>- **1 Visibility**: the "Share Screen" icon does not show that it contains advanced sharing settings.
>- **2 Match with the real world**: "Advanced Sharing Options" is vague for non-expert users.
>- **3 User control**: the default "Only Host" is not communicated.
>- **4 Consistency**: the same icon both starts sharing and opens permissions.
>- **5 Error prevention**: users may start the call without changing the permission.
>- **6 Recognition**: the current setting must be remembered, not shown.
>- **7 Flexibility**: no quick way to switch between "Only Host" and "All Participants".
>- **8 Minimalism**: the advanced option is small and hidden in a corner.
>- **9 Error recovery**: a blocked participant gets no clear explanation.
>- **10 Help**: no tooltip or link explains the advanced options.

###### MODEL-BASED EVALUATION:

Existing models can be used to evaluate interaction. The main examples are:

- **Fitts's law**
- **GOMS** (*Goals, Operators, Methods, Selections*) — a model for **predicting user performance** with an interface.
- **KLM** (*Keystroke-Level Model*) — predicts the **time required for low-level physical tasks** (keyboard and mouse use).
- **Dialog models** — to evaluate **dialogue sequences**, unreachable states, circular dialogues, etc.

> [!example] DEFINITION: FITTS'S LAW (1954)
>$$T = k \cdot \log_2\left(\frac{D}{S} + 1.0\right)$$
>- $T$ = time to move the pointer onto the target
>- $D$ = distance between pointer and target
>- $S$ = size of the target
>- $k$ = constant, about **200 ms/bit**
>
>Consequence: **larger and closer targets are faster to hit**.

###### REVIEW-BASED EVALUATION:

- Uses **results from previous studies**.
- Used to **support or refuse parts of a design**.
- Must ensure that the results are **transferable** to the new design.
- An **expert** is required to ensure that the correct assumptions are made.

___

###### QUICK RECALL

| Item | Answer |
|---|---|
| Expert-based evaluation | Experts judge impact on the typical user |
| Main advantage | Cheap; usable in all phases |
| Main limitation | Does not evaluate real use; only adherence to principles |
| Cognitive walkthrough | Evaluates ease of learning; Polson et al., 1992 |
| CW expert | Cognitive psychology expert |
| CW inputs | System specs, task, typical user, step sequence |
| CW three questions | Know action? See action? Interpret feedback? |
| CW output | Problems + severity on a form |
| Heuristic | Guideline / general principle / practical rule |
| Nielsen & Molich | 10 heuristics, 1994 |
| Heuristic evaluation output | Violations + severity |
| Model-based methods | Fitts, GOMS, KLM, dialog models |
| GOMS | Goals, Operators, Methods, Selections |
| KLM | Keystroke-Level Model; low-level physical tasks |
| Fitts | $T = k \log_2(D/S + 1)$; $k \approx 200$ ms/bit |
| Review-based | Previous studies, transferable, expert needed |

___

###### EXAM TRAPS

> [!warning] WATCH OUT
>- **Cognitive walkthrough is about learning**, not about expert performance or aesthetics.
>- **Heuristic evaluation is not a user test**: no real users are involved.
>- **The 10 heuristics are Nielsen & Molich (1994)**; in this course use the slide list.
>- **Fitts's law** predicts **movement time**; **KLM** predicts **low-level task time**; **GOMS** predicts **performance**.
>- **Review-based evaluation requires transferability** and an expert to check the assumptions.