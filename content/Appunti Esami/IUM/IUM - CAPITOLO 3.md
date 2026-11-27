___

##### IUM — CHAPTER 3: FROM NEEDS TO DESIGN

Once needs are known, they must be turned into something designable: **goals**, **tasks**, **personas**, **scenarios** and **storyboards**. This chapter covers the bridge between research and interface design.

###### FROM NEEDS TO GOALS:

Needs are **human emotional or physical necessities**. They are **verbs** (activities and desires with which the user could use help), **not nouns** (solutions). A useful linguistic test is to phrase them as **"needs a way to…"** or **"needs to be able to…"**.

- **Needs drive goals**: needs are the driving force behind goals (e.g. the need to improve well-being leads to the goal of exercising regularly, monitoring sleep or eating healthier).
- **Multiple goals can derive from a single need.**
- **Goals translate needs into actions**: a goal is a concrete form of a need.
- **Context influences goals, but not needs**: the need "feeling secure" can become "getting a promotion at work" or "installing a security system at home". Goals vary with context and resources; the underlying need remains the same.
- Simplification used in the course: **needs = goals**.

> [!warning] THE "FASTER HORSE" TEST
>"Users need a faster horse" is **not** a need: it is a solution. The need is "a way to move faster from one place to another". If a sentence contains a **noun/object**, it is probably a solution; if it contains a **verb/activity**, it is probably a need.

###### TASK, ACTION, GOAL:

> [!example] DEFINITION: TASK
>«A task is a **goal together with some ordered set of actions**.» (Benyon)
>More precisely, the task is the **structured set of activities** required, used or believed necessary by an agent (human or machine) to achieve a goal using a particular technology. It is broken down into more and more detailed levels until it is defined in terms of **actions**. It says **what** a person wants to do, **not how**, and describes a **complete goal**.

- **Goal**: a state of the application domain that a work system (user + technology) wishes to achieve; specified at particular **levels of abstraction**.
- **Task**: the structured set of activities needed to achieve a goal with a technology.
- **Action**: a task that has **no problem solving** associated with it and **no control structure** — a "simple task".

> [!info] SAME ACTION, MANY LEVELS
>Asked "What are you doing now?", the same action can be described as: typing Ctrl-B → making a word bold → emphasising a word → editing a document → writing a letter → preparing a legal case.
>Going **down** answers **"how?"**; going **up** answers **"why?"**. Task analysis chooses the right level for the design question.

###### TASK ANALYSIS:

> [!example] DEFINITION: TASK ANALYSIS
>Task analysis is the study of **the way people perform their activities**. It aims to determine **what they do** (steps), **what things they use** (artifacts) and **how well they succeed** (goals).

**Example — cleaning the house**

- Steps: get the vacuum cleaner out; fix the appropriate attachment; clean the rooms; when the dust bag gets full, empty it; put the vacuum cleaner and tools away.
- Artifacts: vacuum cleaner, attachments, dust bags, cupboards, rooms…
- Goals: the point of view matters. "Removing dust" is a **narrow** goal; "tidying up after a party", "hosting people for dinner", "having a satisfying evening" are progressively **wider** goals.

**What task analysis teaches**

- What users' goals can be, and what they are trying to achieve.
- What users **actually do** to achieve those goals.
- What **personal, social and cultural experiences** users bring to the tasks.
- How users are influenced by their **physical environment**.
- How previous knowledge and experience influence how they think about work, the **workflow** they follow and the **pain points** they experience.

**Why it is useful**

- Identifying the tasks the application must support.
- Refining or redefining navigation and search.
- Gathering application requirements.
- Developing content strategy and app structure.
- The initial stages of prototyping.
- Performing usability testing.

**Examples of good and bad tasks**

- Good needs/goals: "monitor my health", "better organise my time".
- Derived tasks: "entering health data into a digital tracking system", "setting reminders for daily exercise".
- **Poorly defined tasks**: "improve diet" (not operational, too vague), "use the medical app" (too generic, tied to a specific interface).
- Derived actions: "measure your health parameters… using a tool that is convenient for you", "record the data in a way that allows easy review later".

> [!warning] BAD TASKS
>- **UI steps are not tasks**: "Open the app and tap on 'Travel'" describes an interface, not a user goal.
>- **Multiple unrelated goals are not one task**: "Go into account settings, check messages, then send a present".
>- A task is **technology-independent** and **goal-complete**; a task can be simple (signalling for a ride), moderate (contacting the driver for a forgotten object) or complex (becoming a driver).

**Where task analysis fits**

Observation + interviews + documentation → **task analysis** (extract, sort and classify, iterate and refine) → outputs:

- **Manuals and documentation** — conceptual manuals (from knowledge-based analysis) and procedural/how-to manuals (from HTA).
- **Requirements and systems design** — focus on system **usage** rather than features; suggests candidates for automation; uncovers the user's conceptual model.
- **Detailed interface design** — taxonomies → menu layout; objects/actions → interface objects; task frequency → default choices.

**Characteristics and techniques**

- Task analysis is easier with **well-defined workflows** (planning a trip) or **repeated activities** (scheduling).
- The challenge: we design **interfaces, not tasks**; tasks and objects do not map 1:1 (a web app has multiple tasks); people use the same interface to achieve slightly different results.
- Techniques: **task decomposition** (split into sub-tasks and ordering); **knowledge-based techniques** (information and instructions users need, and how knowledge is organised); **entity–relationship analysis** (actors, objects, relationships, actions); **ethnography** (observation in the use context); **protocol analysis** (observe and document actions while the user **thinks aloud**).

###### HIERARCHICAL TASK ANALYSIS (HTA):

HTA is a **task decomposition** method: it disintegrates tasks into **sub-tasks** that can be analysed using the **logical sequence for execution**, to achieve the goal in the best possible way. A hierarchy organises elements according to **prerequisite relationships**.

**Example — how to clean a house**

```mermaid
graph TD
    T0["0. Clean the house"] --> T1["1. Get the vacuum cleaner out"]
    T0 --> T2["2. Fix the appropriate attachment"]
    T0 --> T3["3. Clean the rooms"]
    T0 --> T4["4. Empty the dust bag"]
    T0 --> T5["5. Put the vacuum cleaner and attachments away"]
    T3 --> T31["3.1 Clean the hall"]
    T3 --> T32["3.2 Clean the living rooms"]
    T3 --> T33["3.3 Clean the bedrooms"]
```

- **Indentation and numbering** denote the levels.
- **Plans** describe **in what order** and **under what conditions** sub-tasks are performed; plans are labelled by the task they describe.
- **Plan 0**: do 1 – 2 – 3 – 5 in that order; when the dust bag gets full, do 4.
- **Plan 3**: do any of 3.1, 3.2 or 3.3 in any order, depending on which rooms need cleaning.

> [!info] NOTES ON THE EXAMPLE
>- Not all tasks are **mandatory**: task 4 is needed only if the bag is full.
>- The **order** of operations may be **free**: rooms may be cleaned in any order.
>- The hierarchy can be **refined** with additional knowledge or context.

**Expanding the hierarchy**

Each task is decomposed **iteratively and recursively**, answering: *"What sub-tasks must be accomplished in order to perform the main task?"* The answer comes from direct observation, expert opinion, documentation, etc.

Procedural knowledge elicitation techniques: observation and re-enactment; asking about **procedures and triggers (pre-conditions)**; asking *"What happens if X goes wrong?"*; sorting steps into the appropriate order.

**When to stop**

- It depends on the **intended usage** of the HTA (design vs documentation vs troubleshooting…).
- Expand **only relevant tasks**.
- "Simple" tasks should be **obvious to users** and should not contain **hidden risks of failure**.
- **Motor actions** are the lowest level, and are not always needed.

**Refining the HTA**

- **Checking matched actions**: is there a "turn off" without a "turn on"?
- **Restructuring**: "make pot" may be a meaningful task that groups related actions.
- **Balancing complexity**: is "pour tea" simpler than "make pot"?
- **Generalising**: what if we want to make one or more cups?

**Plan constructs**

| Construct | Meaning |
|---|---|
| **Fixed sequence** | 1.1 then 1.2 then 1.3 |
| **Optional tasks** | if the pot is full, do 2 |
| **Wait for events** | when the kettle boils, do 1.4 |
| **Cycles** | do 5.1, 5.2 while there are still empty cups |
| **Time-sharing** | do 1; at the same time… |
| **Discretionary** | do any of 3.1, 3.2 or 3.3 in any order |
| **Mixtures** | most plans combine several of the above |

###### KNOWLEDGE-BASED ANALYSIS AND TAXONOMIES:

**Knowledge-based analysis** aims to understand the **knowledge required for a task**: to provide training material and how-to manuals, take advantage of common knowledge across tasks, and organise information and navigation in the application. It focuses on **objects used** in the task and **actions performed**.

**Taxonomies** represent **levels of abstraction**; the grouping depends on the **purpose**. Example: a taxonomy of car controls. Declarative knowledge elicitation techniques: established convention and existing documentation; asking users to list objects (**card sorting**); structured interviews listing **nouns and verbs**. Concepts are grouped according to **general–specific** relationships.

**Modelling depends on the goals**:

- **Functional decomposition** — *what they do*.
- **Positional decomposition** — *where they are located*.
- Both views are correct and useful in different contexts.

More complex formalisms (**task descriptive hierarchies**) aim at capturing several points of view in a unique model — not studied in this course.

**From taxonomies to interfaces**: a typeface is described by **font, style, size, colour**; different effects may be applied; moving in the dialog window explores different related concepts in the taxonomy.

###### SCENARIOS:

> [!example] DEFINITION: SCENARIO
>A **scenario** is a description of **how the user engages the interactive system to solve a specific task/goal** — a **story for design**, a rich story of interaction. It can be a written summary, a use case, a graphical sketch (**storyboard**), a flowchart or a transition diagram.

Scenarios exist at different levels of detail:

```mermaid
graph LR
    S["STORIES<br/>from needfinding"] --> C["CONCEPTUAL (abstract) SCENARIOS<br/>generate ideas · specify requirements<br/>abstract tasks · no technology"]
    C --> CO["CONCRETE SCENARIOS<br/>one possible solution<br/>technology in context<br/>key design features included"]
    CO --> U["USE CASES<br/>specification and implementation<br/>towards software engineering"]
```

- **Stories** — from needfinding; used to understand what people do and what they want.
- **Conceptual (abstract) scenarios** — used for generating ideas and specifying requirements; abstract tasks from stories; **no reference to technology**; may lead to different concrete scenarios.
- **Concrete scenarios** — used for envisioning ideas and evaluation; one possible solution to a conceptual scenario; show how technologies are used **in the user context**; include key design features.
- **Use cases** — used for specification and implementation, moving towards software engineering.

###### PERSONAS:

> [!example] DEFINITION: PERSONAS
>**Personas** are **semi-fictitious representations of real users**, created on the basis of **demographic, behavioural and psychographic** data. They represent **categories of users** with specific characteristics, goals and needs. They are an instrument used in interface design: **abstract models of real users** that help understand needs and behaviours during design.

**Elements of a persona**

- **Name** — gives an identity.
- **Photo** — enables a more human connection.
- **Demographic characteristics** — age, sex, profession, education, etc.
- **Goals** — what the person tries to achieve with the interface.
- **Frustrations** — challenges and problems the person may experience.
- **Behaviours** — how the person uses the system, their habits.

**Advantages**

- **Create empathy** — designers can acquire a perspective similar to the user's, having internalised the persona's goals, needs and desires.
- **Develop focus** — it makes clear that you cannot design for everyone, otherwise you risk designing for nobody.
- **Communicate and reach consensus** — they help communicate research conclusions to people who could not attend the user meetings.
- **Take decisions** — seeing the world from the user's perspective makes it easier to determine what is useful and what is an edge case.
- **Measure effectiveness** — personas can act as **substitutes for users**.

###### PERSONAS, SCENARIOS AND DESIGN FICTION:

A **scenario** is an **informal narrative description** (Carroll, 2000) that:

- describes activities or tasks **in the form of a story**;
- allows discussion of **context, needs/goals and requirements**;
- **does not describe the software or the interface**;
- uses the **user's vocabulary**;
- may refer to **one or more personas**.

> [!info] PERSONA, SCENARIO, GOAL
>- **Persona**: *who* is the protagonist — attitudes, motivations, objectives, pain points.
>- **Scenario**: *when, where and how* the story unfolds, as a sequence of events.
>- **Goal**: *what* the persona wants to obtain; once it is reached, the scenario ends.
>Thinking in terms of the goal helps limit the scenario to **a single use** of the product.
>Every scenario is a **use experience from the point of view of one persona**.

**Design fiction** (Sterling, 2005) communicates **the world in which a future technology is placed**: it describes a **future situation**, with new technologies and a new vision of the world; it allows exploring **ethics, emotions and context** without implementation constraints. Examples: privacy and surveillance in the novel *The Circle*; "the user is a horse!" (Baumer et al., 2018).

**Types of scenario**: textual, audio, video; animated scenarios for wearable alarms for the elderly (Keirnan et al., 2015). Scenarios follow the **"overcoming the monster"** plot (a problem to solve), while design fiction follows **"voyage and return"** or **"quest"** (Blythe, 2017).

> [!warning] PERSONAS ARE NOT STEREOTYPES
>A persona is built **from data** and represents a **category** of users, not an invented individual. Writing personas and scenarios is hard at first: the risk is **mixing persona details with scenario details**. Keep them separate: the persona is *who*, the scenario is *what happens*.

###### STORYBOARDS:

> [!example] DEFINITION: STORYBOARD
>A **graphical depiction of the outward appearance of the intended system, without any accompanying system functionality**. It is a **hand-drawn comic** that features the execution of a task (like a concrete scenario), made of **a few panels** (a sequence of sketches). It communicates **flow**, showing what happens at **key points in time**.

**What a storyboard contains**

- **Illustrates a goal** for the task.
- Shows **how a task unfolds**, with people interacting among themselves and with devices — repeated for all significant steps.
- At the end, shows **how the goal is accomplished** (a satisfactory outcome).
- **Always includes people.**
- **No artistic skills are required**: it is not about "nice pictures", it is about **communicating ideas**.

**What storyboards should convey**

- **Setting** — people involved, environment, task being accomplished.
- **Sequence** — what steps are involved (not the detailed UI; the role the UI plays in helping users achieve the goal); what leads someone to use the system (**the trigger**); what task is illustrated.
- **Satisfaction** — the motivation for the user, the end point after all steps, the end result, the need being satisfied.

**Handling dynamicity**

- **Traditional storyboarding** — "comic book" conventions: actors, speech bubbles, background; notes attached to each scene.
- **Scored storyboards** — when the UI is highly dynamic or contains specific media: annotations on **movement, colours, sounds**…
- **Text-only storyboards** — when interaction behaviour is too complex for an illustration: a longer text description.

**Why hand-drawn?**

- **Quick**: no time spent in graphics tools (which push you to focus on details); you can experiment with different scenarios.
- **Imprecise**: users feel free to express more comments and suggestions than with a polished version; they focus on **content**, ignoring graphics; no distraction from fonts, colours, icons.

**Benefits**

- Emphasise **how an interface accomplishes a task**.
- Focus the conversation and feedback on **user tasks**.
- Get everyone on the same page about the app's **goals**.
- Avoid **nitpicking** about UI details (buttons, etc.).

**Storyboards II — practical rules**

- Ask: which needs do we want to satisfy? Why should people use it? What must it allow them to do?
- Identify the **tasks** to support in the UI through **task analysis**: the tasks or sub-activities the user must perform to carry out the general activity and satisfy the selected needs.
- At this level we care about the **role of the UI, not its functions**: who is involved (users/actors), environment/context, tasks. **We are not designing the interface yet.**
- Constraints: **efficiency** (do not waste time), **comprehensibility** (readable task description), **communication** of tasks to other designers.
- Format: **freehand comics**, simple and clear drawings (you need not be a comic artist), **little text**, **few (2–4) panels per task**.
- **Do not draw screens** in the storyboard: they have not been designed yet, and drawing them would constrain the still-open task decisions.
- Advantages: shows a system and its context of use; can be shared; does not tie you to a particular interface; can be drawn (and corrected) in minutes; supports discussion and improvement.
- Quantity: usually **one storyboard per 1–2 tasks**; consider only the **main tasks** initially; "doing everything" is a very common mistake — **reduce**; generally **2–4 storyboards for 3–5 tasks** are enough.

___

###### QUICK RECALL

| Item | Answer |
|---|---|
| Need | Verb/activity ("needs a way to…") |
| Goal | State of the application domain to achieve |
| Task | Goal + ordered actions; what, not how |
| Action | Task with no problem solving and no control structure |
| HTA | Task decomposition into sub-tasks + plans |
| Plan | Order and conditions of sub-tasks |
| Lowest HTA level | Motor actions (not always needed) |
| Functional vs positional decomposition | What they do vs where they are |
| Persona | Semi-fictitious representation of a user category |
| Scenario | Narrative of one use from one persona's viewpoint |
| Design fiction | Future world with new technology; explores ethics/context |
| Storyboard | Hand-drawn comic of a task, no UI functionality |
| Panels per task | 2–4 |
| Storyboards for 3–5 tasks | 2–4 |

___

###### EXAM TRAPS

> [!warning] WATCH OUT
>- **Task ≠ goal ≠ action**: the goal is the state to reach, the task is the structured activity, the action is the atomic step.
>- **HTA is not a flowchart of the UI**: it models user tasks and their plans.
>- **Plans** are not optional decoration: they encode order and conditions.
>- **Conceptual scenarios contain no technology**; concrete scenarios do.
>- **Personas are data-based categories**, not stereotypes; scenarios describe **one** use and **end when the goal is reached**.
>- **Storyboards are not prototypes and not screen designs**: they show tasks and context, not interface details.