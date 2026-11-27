___

##### IUM — CHAPTER 2: NEEDFINDING

Needfinding is the first phase of the human-centred design process: before designing anything, we must understand **who** the users are, **what** they need, **how** they do things now and **in which context**. This chapter covers observation, interviews, questionnaires, diaries and contextual inquiry.

###### NEEDFINDING IN THE DESIGN PROCESS:

The human-centred design process links what people want to what is built.

```mermaid
graph LR
    N["NEEDFINDING<br/>What is wanted<br/>interviews · ethnography<br/>what is there vs what is wanted"] --> A["ANALYSIS<br/>scenarios · task analysis"]
    A --> D["DESIGN<br/>guidelines · principles"]
    D --> I["IMPLEMENT AND DEPLOY<br/>precise specification<br/>architectures · documentation · help"]
    D --> P["PROTOTYPE"]
    P -->|"dialog notations"| D
    P -->|"evaluation heuristics"| A
```

> [!example] DEFINITION: NEEDFINDING
>**Needs** are **gaps in a system**. **Needfinding** is **discovering opportunities by recognising these gaps**. It means figuring out the story of *what* and *why*, and then telling a new one.

The main needfinding questions are:

- What do users need?
- Who are the users?
- How are they doing it now?
- What is the context in which they are doing it?
- Can't we just ask them?

The last question is deliberately provocative: asking is not enough, because users often cannot report what they actually do.

###### KNOW YOUR USERS:

There are three ways to get to know users, and they can be combined.

- **Talking to users** — surveys, interviews, direct involvement (**participatory design**); understand real current behaviour, **pain points**, **workarounds**.
- **Watching users** — observation sessions, video recording (and analysis), diaries; analyse their work (artifacts, processes, action sequences); discuss the findings with users, which may reveal the **why**.
- **Imagining users** — when real users are not available; build "imaginary" users, i.e. **personas**: detailed descriptions of hypothetical persons in a given role.

Two warnings are repeated:

> [!warning] WHO IS *NOT* A USER
>- **You are not a representative user**: designers' and developers' skills, knowledge, attitude, background and interests are unlike those of users (except by chance).
>- **The client is not a representative user**: bosses, managers and directors believe they know their employees and their jobs — actually, they don't.
>- Do not think of "generic" users: **split the categories** (uniform or different groups, young/old, novice/experienced), and always seek the **actual** users.

###### THE METHOD TOOLBOX:

| Method | What it gives | Main risk |
|---|---|---|
| Observation / ethnographic research | Real behaviour in context, tacit knowledge | Misinterpretation; disrupting practice; overlooking details |
| Diaries | Long-term, multi-location behaviour | Low motivation; subjective notes |
| Interviews | Depth, unexpected information, motivations | Subjective; time-consuming; users cannot report accurately |
| Focus groups | Group discussion among users | Dominant participants; group pressure |
| Surveys / questionnaires | Many respondents, quantitative analysis | Shallow; no follow-up; biased by memory |
| Contextual inquiry | Observation + interview *in situ* | "Interview mode"; evaluator bias |

###### OBSERVATION:

Observation means studying **users**, in **their environment**, while they **work and live**. Its purposes are to identify needs, understand goals and identify existing problems.

> [!info] THE MINDSET
>«Fall in love with the problem, not with the solution.» — Uri Levine.
>Observe **without already knowing what you are looking for**, be **open to unexpected discoveries**, and accept that observation is what will let you **define the problem**.

**What to observe**

- What people are doing now.
- Their goals.
- Which tools they use.
- The **macro-activity** of which the observed activity is part.
- The context.
- The moments of the day.
- Similarities and differences across people.

**How to observe**

- *Without involving the user*: spend time near the user without disturbing them; observe in the street, in bars, on the bus; watch video recordings.
- *Putting yourself in the user's shoes*: "work" together; ask to be taught every step of the process; pay attention to **practices** — tricks, shortcuts, modifications, aids (e.g. for memory); notice errors.
- *Listening and observing*: avoid influencing users; set aside your own problems and goals; let users talk; focus on what they tell — **emotions, fears, frustrations**.

> [!warning] PERCEPTION IS OFTEN WRONG
>Users' perception of their own activity is often **unconsciously wrong**. Pay attention both to **what users do** and to **what they say they do**: the gap is an **opportunity for innovation**.
>Also: **do not confuse needs and solutions**. Needs open new possibilities; solutions limit innovation. Starting with a solution in mind can prevent imagining something new and revolutionary.

**Process vs practice**

- **Process**: how things are *officially* supposed to happen, and are officially part of training.
- **Practice**: the set of **workarounds, practical tricks and information learnt from the field and experience** that are part of daily activities.

Observation is especially good at capturing **tacit (unspoken) knowledge**, and the five things to learn are: what people do now; their values and goals; how activities are embedded in a larger ecology; similarities and differences across people; other types of context such as time of day.

**Controlled vs naturalistic observation**

| | Controlled (lab) | Naturalistic ("in the wild") |
|---|---|---|
| Reproducibility | Easy to reproduce | Difficult to make replicable |
| Analysis | Easy: quantitative data needs less effort | Qualitative; depends on the observer |
| Speed | Quick to conduct | Expensive and time-consuming |
| Realism | Artificial setting | People meet real frustrations and benefits |
| Ideation | Less rich | More useful for ideation |
| Sample | Controlled | Hard to get a representative sample |
| Variables | Controlled | External variables cannot be manipulated (e.g. weather) |
| Main bias | **Hawthorne effect** | Observer dependence |

> [!example] DEFINITION: HAWTHORNE EFFECT
>The **distortion of behaviour caused by the act of observing** someone: being observed can change the way a person performs a task.

**Blending in**

| Complete observer | Complete participant |
|---|---|
| "Becoming part of the wall" | "Becoming one of them", like a spy |
| Avoid being intrusive or modifying behaviour | Undergo a training process |
| Avoid video-recording or interruptions | Learn official and matter-of-fact information from co-workers |
| Schedule time to discuss observations | Observe all practices and validate observations with the others |

**Data collection**

- **Subjective**: impressions; ranking/ratings by users on different questions; written summary report; artifacts and "hints" in the workplace.
- **Objective**: anecdotes; critical incidents; observed errors; observed workarounds.

> [!info] PATIENCE
>Observations can look routine and familiar ("there is nothing more to learn"). Beware boredom and frustration: **new insights often come from nuances and details**.

###### INTERVIEWS:

Interviews are **informal and cheap**, allow depth, and can reveal **unexpected information**. On the other hand they are **subjective** and **time-consuming**.

**Who to interview**

- People **representative of the target users** (all stakeholders).
- Users of a **similar system**.
- People who are **not potential users** (useful for a new product).
- If necessary, approximate with similar users; offer **incentives**, motivations or small gifts.
- How to find them: social networks, friends of friends, incentives — **non-ideal participants are better than nothing**, and everyone has something interesting to say.

**Guidelines**

- Prepare the questions in advance.
- Record the interview (or have a note-taker).
- Ask for **consent** for privacy.
- Encourage the interviewee to **go deeper** into answers.
- Remain **neutral** with respect to the positions expressed.

**Bad questions to avoid**

- Questions whose answer is obvious or which **contain the answer**.
- Questions that are **too generic**.
- Questions that ask the user to **replace the designer** ("what feature would you like?"): users are experts in their domain, not in design.
- Questions based on **hypothetical scenarios**: users cannot imagine the complete environment or an unusual situation.
- Questions about **frequency** ("how often do you…?"): humans are very bad at estimating; use **log analysis** if an application already exists.
- **Binary (yes/no)** questions: they yield no motivation.
- Questions beginning with **"would you like…?" / "would you use…?"**: leading.
- Questions that **suggest possible answers**: trust the question, ask it and **wait in silence**.

**Good questions**

- **Open-ended**, with follow-up discussion.
- **Direct, concrete, specific**, asking for detailed answers.
- In the **language of the user**.
- Focused on **situations known to the interviewee**.
- Asking **when** (but not too far back in time).
- For quantitative questions (e.g. Likert 1–5), always ask **what "4" means** to the respondent.
- Always **pilot** the questions with a small trusted group.

> [!example] OPEN-ENDED EXAMPLES
>- "Tell me about your typical day."
>- "Tell me three good things about… and three bad things."
>- "What has gone wrong with the application recently? How did you cope?"
>- "What else should we have asked about?"

**Running an interview**

A common sequence (Robson & McCartan, 2016):

1. **Introduction** — the interviewer introduces themselves, explains the purpose, reassures about ethical issues, asks permission to record. It should be **exactly the same for each interviewee**.
2. **Warm-up** — easy, non-threatening questions (including demographics).
3. **Main session** — questions in a logical sequence, with the more probing ones at the end. In a **semi-structured** interview the order may vary between participants.
4. **Cooling-off** — a few easy questions to defuse tension.
5. **Closing** — thanks, recorder off or notebook away, signalling the end.

> [!info] THE SECOND REPLY
>Give the interviewee enough time: the **second reply is often more interesting than the first**.

###### SPECIAL INTERVIEWS:

- **Lead users**: users who have **new needs before everyone else**; particularly competent and sophisticated; they **find solutions to their needs themselves** and benefit significantly from them. They indicate the needs that **many will have in the near future**.
- **Extreme users**: users who **push an existing system to the extreme**; they find problems that are otherwise hard to detect; their needs and workarounds are **amplified and more visible**. Their needs are also the needs of others, but more evident.
- **Experts**: exploit sector knowledge; they can discuss **more difficult or abstract problems**; their experience offers **aggregated, reliable information** about user behaviour.
- **History interviews**: to understand **sequences of events** that explain user behaviour.
- **Process mapping**: ask the interviewee to **describe the whole process**.
- **Laddering**: repeatedly ask **"why? why? …"**.
- **Cultural context**: unstructured interviews to understand the **context**.
- **Intercepts**: **a single question**.

###### QUESTIONNAIRES AND SURVEYS:

A questionnaire is a **set of questions identical for all users**. It is **fast**, collects **many answers quickly**, and can be analysed **more rigorously**. Question types include open, closed, single answer, multiple answer, rating scales and ranking.

Limits: less flexible than interviews; you must think **in advance about how answers will be analysed**; it must be designed carefully and **tested on a few users (pilot)**.

- Online surveys are **familiar, cost-effective** and can reach a **very wide audience**; results are easily visualised and analysed statistically.
- Define the **goal** first: decide which statistics and charts you need, *then* design the structure and questions.
- **Risks**: good for a **shallow view over a large base**, not for deep analysis; **no follow-up**; **biased data** if questions rely on memory or on sensitive issues (money, emotions); finding a **representative target population** (use **stratification**).
- **Structure**: declare purpose and expected time; one or more sections with targeted questions; background information; keep **mandatory fields to a minimum**.
- **Background information**: demographics (age, gender, origins, native language, education, income); experience with computers (applications, length, depth, formal training vs self-teaching); job responsibilities (decision-making influence, managerial roles, motivation); personality style (introvert/extrovert, risk-taking/risk-averse, early/late adopter, systematic/opportunistic); reasons for **not** using an interface (inadequate services, too complex, too slow, afraid); familiarity with features.
- Tools: SurveyMonkey, TypeForm, Client Heartbeat, Survey Planet; **Google Forms** is free and simple (questions and flow, email/web distribution, automatic statistics and spreadsheet export).

**Types of questions**

- **Open-ended**: solicit specific motivation, avoid generic answers; require a methodology for analysing responses.
- **Closed-ended**: only one possible choice; **ordinal** values (ordered scale, e.g. 1–5) or **nominal** values (alternatives with no ordering, e.g. city or department).

**Measurement scales**

| Scale | Properties | Examples | Meaningful statistics |
|---|---|---|---|
| **Nominal** | Distinct, pairwise disjoint classes; **no ordering** | Gender, city, course, preferred colour, room | Counting, frequency, **mode** |
| **Ordinal** | Distinct classes, **pre-defined ordering**, **no defined distance** | University scores, Likert, stars, thumbs up/down | Ordering, **median**, quartiles, percentiles, rank |
| **Interval** | Numerical, **arbitrary zero**, arbitrary unit | Date, hour, temperature | **Mean**, variance |
| **Ratio** | Numerical, **fixed zero**, arbitrary unit | Duration of a task, length, age | **All** statistics |
| **Absolute** | Integer corresponding to the **cardinality of a set** | Number of employees | All |

> [!example] DEFINITION: LIKERT SCALE
>A scale asking for the **level of agreement** with a statement.
>- Extreme values are very rarely selected.
>- An **even number of levels prevents a "neutral" response**.
>- 4-level: Strongly Disagree / Disagree / Agree / Strongly Agree.
>- 5-level: Strongly Disagree / Disagree / Neither agree nor disagree / Agree / Strongly Agree.
>- Numerical ranges: 1–5, 1–7, 1–9.

> [!warning] QUESTIONNAIRE WARNINGS
>- If possible, use **two simpler questions instead of one complex one** (separate the factors of interest).
>- **Avoid negative words** in the question.
>- **Biased questions solicit biased responses**.

###### DIARIES, PAGER AND CAMERA STUDIES:

- **Diaries** move observation into the **daily routine**, with the help of users. They are needed because observing users for **long periods in many locations** is impossible for an observer. Users note their actions **when they perform a specific action** or **at predefined time intervals**; strong motivation (incentives) must be ensured; analysis can be **off-line** or inside an interview. Used for **sporadic activities** and **longitudinal studies**; apps exist.
- **Pager studies** ask participants to **stop and take note in real time**, at a particular moment of the day or in a particular place. They are **asynchronous** with respect to the user's activity; notes can be free or forms; the goal is to find **patterns or repetitions**.
- **Camera studies** give users a **video camera** to record their own activity, so that the researcher can see it **"with the user's eyes"**.

###### CONTEXTUAL INQUIRY:

> [!example] DEFINITION: CONTEXTUAL INQUIRY
>**Contextual inquiry = inquiry of context.**
>- *Context*: the research takes place in the users' **natural environment**, as they conduct their activities the way they normally would.
>- *Inquiry*: the researcher **watches the user performing the task and asks for information** to understand how and why users do what they do.
>Observation and interviews are **mixed**: participants are observed while performing tasks and **simultaneously talk about what they are doing**. Participants take a more **active role**, like an apprentice with their craftsman.

**Contextual inquiry vs interviews**

- Interviews and surveys rely on users' ability to **recall and explain** a process they are removed from at that moment.
- People summarise their processes, leaving out **reasoning, motivation and underlying mental models**, so you often get only a superficial understanding.
- Instead, **people can easily talk about what they are doing and why, while they are doing it**: you see interruptions, superstitious behaviours and illogical processes.

**Contextual inquiry vs observation**

- Contextual inquiry works well for understanding **in-depth thought processes** and the **underlying structure** of activities.
- Direct observation works better when the activity **does not require in-depth thought** (e.g. designing an e-commerce page), or when people **cannot or should not be interrupted or distracted** (e.g. doctors in hospitals). In these cases a valid option is **observation followed by an interview**.

**Risks and downsides**

- Participants always go into **"interview mode"**: working and demonstrating while being interviewed is unfamiliar, and they may start summarising.
- It becomes a **show-and-tell of frustrations** with the current solution, although the purpose is to understand thoughts and work process regardless of the solution.
- **You introduce biases**: approach it objectively, without preconceived notions, treating everything you learn with the same importance.
- **You bias the user**: participants may adjust their process to fit the discussion or your interpretations.

___

###### QUICK RECALL

| Item                     | Answer                                             |
| ------------------------ | -------------------------------------------------- |
| Need                     | A **gap** in a system                              |
| Needfinding              | Discovering opportunities by recognising gaps      |
| Hawthorne effect         | Behaviour changes because it is being observed     |
| Process vs practice      | Official procedure vs real workarounds and tricks  |
| Controlled observation   | Lab, reproducible, quantitative, Hawthorne effect  |
| Naturalistic observation | "In the wild", realistic, hard to replicate        |
| Complete observer        | "Part of the wall", non-intrusive                  |
| Complete participant     | "One of them", like a spy                          |
| Lead user                | Has new needs first and solves them alone          |
| Extreme user             | Pushes the system to the limit; amplified needs    |
| Laddering                | Ask "why?" repeatedly                              |
| Intercept                | A single question                                  |
| Contextual inquiry       | Observation + interview in the natural environment |
| Even Likert levels       | Prevent the neutral response                       |
| Nominal scale            | No order; mode                                     |
| Ordinal scale            | Order, no distance; median                         |
| Interval scale           | Arbitrary zero; mean                               |
| Ratio scale              | Fixed zero; all statistics                         |
| Nielsen                  | At least 3–5 users for evaluation                  |

___

###### EXAM TRAPS

> [!warning] WATCH OUT
>- **Needs ≠ solutions**: "needs a faster horse" is a solution disguised as a need.
>- **You and the client are not representative users.**
>- **Observation ≠ contextual inquiry**: the first watches, the second watches *and asks* while the task is performed.
>- **Naturalistic observation** is more realistic but **less replicable**; controlled observation is the opposite.
>- **Likert with an even number of levels** deliberately removes the neutral option.
>- **Frequency questions** are unreliable: humans are bad at estimating; prefer log analysis.
>- **Open-ended** questions give motivation but need analysis methodology; **closed-ended** are easy to analyse but constrain answers.