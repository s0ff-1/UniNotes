___

##### IUM — CHAPTER 6: EVALUATION II — EXPERIMENTS AND A/B TESTING

Observational methods are rich but subjective. **Experiments** add controlled measurement: they try to establish whether a change in one variable actually causes an effect on another. **A/B testing** is the simplest and most common form of experiment in online products.

###### FROM OBSERVATION TO CONTROLLED MEASUREMENT:

> [!example] DEFINITION: EXPERIMENTAL EVALUATION
>Experimental evaluation is a **controlled assessment of specific aspects of interactive behaviour**. The evaluator **chooses the hypothesis** to verify, determines it by **measuring participants' behaviour**, and compares **several experimental conditions that differ only in the value of one controlled variable**. Variations in the behavioural measure are **attributed to the different conditions**.

> [!info] WHY EXPERIMENTS
>Observation tells you **what** happens; an experiment tries to establish **whether a change caused an effect**.

###### THE INGREDIENTS OF AN EXPERIMENT:

- **Subjects/participants** — a **representative and sufficient** sample.
- **Variables** — what to change and what to measure.
- **Hypothesis** — a **provisional idea whose value must still be ascertained**.
- **Experimental design** — how the experiment will be carried out.

###### VARIABLES:

> [!example] DEFINITION: INDEPENDENT AND DEPENDENT VARIABLE
>- **Independent variable (IV)**: the characteristic that is **modified to produce different conditions** (e.g. interface style, number of menu items).
>- **Dependent variable (DV)**: the characteristic that is **measured** in the experiment (e.g. time taken, number of errors).

###### HYPOTHESES:

> [!example] DEFINITION: H1 AND H0
>- **Alternative hypothesis (H1)**: a variation of the IV **causes a difference** in the DV. Example: "the error rate increases as the font size decreases".
>- **Null hypothesis (H0)**: there is **no difference** in the DV. Example: "no variation when the font size changes". The goal is to **refute H0**.

###### CONDITIONS AND DESIGN:

> [!example] DEFINITION: CONTROL AND EXPERIMENTAL CONDITION
>- **Control condition**: the **baseline** condition, without the modification.
>- **Experimental condition**: like the control, but with **one single IV modified**.
>The control condition guarantees that it is the **change in the IV** that causes the measured change in the DV.

The design steps are: choose the dependent and independent variables (the IVs should be simple, ideally **one at a time**); choose the participants; choose the method — **between subjects** or **within subjects**.

| | Between subjects (different groups) | Within subjects (same people) |
|---|---|---|
| **Who** | Each participant is assigned to **one condition** and performs the test **once** | Each participant performs **all conditions**, so the test **two or more times** |
| **Pros** | Not affected by **learning transfer** | Fewer participants, less expensive; user differences influence the evaluation less |
| **Cons** | More participants needed; differences between users can alter the result | Affected by **learning transfer** |

**Mitigating learning transfer** — half of the participants perform the control condition first and then the experimental one; the other half perform the experimental one first and then the control. This **counterbalancing** distributes the order effect uniformly across conditions, but **does not eliminate it**.

###### ANALYSING THE DATA:

Look at the collected data (possibly with a graph), look for **outliers** and decide how to treat them, and **keep the original raw data**, which may be useful later.

Data types: **discrete or continuous**; continuous variables are often **positive** (e.g. time taken); independent variables are typically **discrete** (two or more conditions); **parametric tests assume that the DV follows a normal distribution**.

| Data | Between subjects | Within subjects |
|---|---|---|
| **Normal** | Independent-samples **t-test** | Paired-samples **t-test** |
| **Non-normal** | **Mann–Whitney** | **Wilcoxon** |
| **Categorical** | **Contingency tables (chi-square)** | **Contingency tables (chi-square)** |

Hypothesis testing decides whether to **reject the null hypothesis**; e.g. "we can reject H0 with 99% confidence", i.e. $p < 0.01$.

> [!example] DEFINITION: P-VALUE AND α
>- **p-value**: the probability of observing data **this extreme (or more)** if H0 were true.
>- **α**: the **significance threshold**, fixed **before** the experiment (usually 0.05 or 0.01).
>- If $p < \alpha$ we **reject H0**; if $p \geq \alpha$ we **cannot reject it**, but this does **not prove that H0 is true**.

> [!warning] TYPE I AND TYPE II ERRORS
>- **Type I error**: rejecting H0 when it is true — a **false positive**, with probability **α**.
>- **Type II error**: not rejecting H0 when it is false — a **false negative**.
>- **Power** $(1-\beta)$: the probability of detecting a real effect; it **grows with the sample size**.

###### HOW TO RUN AN EXPERIMENT:

1. Formulate the **alternative and null hypotheses**.
2. Choose the **independent and dependent variables**.
3. Choose the **participants** (representative and sufficient sample).
4. Choose the **design**: between or within subjects, with a **control condition**.
5. **Conduct** the experiment and collect the data.
6. **Analyse** the data: graphs, outliers, appropriate test.
7. Decide whether to **reject H0** and interpret the results.

###### A/B TESTING:

> [!example] DEFINITION: A/B TESTING
>One of the **simplest usability experiments**: **one independent variable with two values (A and B)**, and **two experimental conditions** — A (control) and B (variant). It is usually used for **online tests** (e.g. websites): each user **randomly receives one of the two conditions**.

- **H0**: there is no difference between A and B.
- **H1** (to be demonstrated): there is a **statistically significant difference** between A and B.
- We reject H0 if the **p-value is below the threshold α**, usually 0.05.
- The most common test for comparing two means is the **t-test** (it assumes approximately normal data).
- To compare **conversion rates**, the **z-test** or **chi-square** is often used.

**HubSpot example**

- Three variants of the homepage: **A (control), B, C**.
- Starting hypothesis: the video on the homepage was little watched, so the **hero image** is tested.
- Main dependent variable: **conversion rate (CVR)**, i.e. sign-ups.
- Secondary variables: **click-through on the call-to-action (CTA)** and engagement.
- Result: variant **B had a CVR 6% higher than control A**.

| Pros | Cons |
|---|---|
| Simple to design and implement | Only suitable for **comparing two conditions** |
| Result easy to measure | Difficult to decide **what to measure** (A and B) in some cases |
| Very clear result | Detecting **small differences requires many users** |

___

###### QUICK RECALL

| Item | Answer |
|---|---|
| Experimental evaluation | Controlled assessment of specific aspects of interactive behaviour |
| IV | What is changed to create conditions |
| DV | What is measured |
| H1 | The IV causes a difference in the DV |
| H0 | No difference in the DV; goal is to refute it |
| Control condition | Baseline without the modification |
| Experimental condition | Control + one IV changed |
| Between subjects | One condition per participant |
| Within subjects | All conditions per participant |
| Main within-subject risk | Learning transfer |
| Counterbalancing | Distributes order effect, does not eliminate it |
| Normal between | Independent t-test |
| Normal within | Paired t-test |
| Non-normal between | Mann–Whitney |
| Non-normal within | Wilcoxon |
| Categorical data | Chi-square / contingency tables |
| p-value | Probability of such extreme data if H0 true |
| α | Significance threshold fixed before the experiment |
| Type I error | False positive, probability α |
| Type II error | False negative |
| Power | $1-\beta$; grows with sample size |
| A/B testing | One IV, two values, two conditions, random assignment |

___

###### EXAM TRAPS

> [!warning] WATCH OUT
>- **The control condition is what guarantees causality**, not the number of participants.
>- **Between** = different people; **within** = same people. Their pros and cons are **mirrored**.
>- **Counterbalancing reduces but does not remove** the order effect.
>- **p ≥ α does not prove H0**: it only means you cannot reject it.
>- **Type I** is the false positive (α); **type II** is the false negative (β). **Power = 1 − β**.
>- **A/B testing compares exactly two conditions**; with more variants it is no longer a simple A/B test.