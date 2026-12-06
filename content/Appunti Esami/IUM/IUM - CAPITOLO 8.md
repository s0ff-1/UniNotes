___

##### IUM — CHAPTER 8: DEVELOPING INTERACTIVE SYSTEMS — WATERFALL, AGILE, AGILE UCD

This chapter compares the **waterfall** lifecycle with **iterative/agile** approaches, and presents **Agile UCD** as the combination of user-centred design and agile delivery.

###### THE WATERFALL MODEL:

The **waterfall** (cascade) model is a **linear sequence** of phases:

```mermaid
graph TD
    R["Requirements specification"] --> A["Architectural design"]
    A --> D["Detailed design"]
    D --> C["Coding and unit testing"]
    C --> I["Integration and testing"]
    I --> O["Operation and maintenance"]
```

###### LIFE-CYCLE ACTIVITIES:

- **Requirements specification** — the designer and the client try to **capture what the system must offer**, expressed in natural language or in more precise languages, for example with a **task analysis**.
- **Architectural design** — a **high-level description of how the system will provide the required services**: decomposition into main components, relations among them, and satisfaction of **functional and non-functional** requirements.
- **Detailed design** — refinement of the architectural components and their relations to identify the **modules to implement separately**, guided by **non-functional requirements**.

> [!info] THE PROBLEM WITH LINEARITY
>The activities of the software life cycle **cannot be assumed to follow a linear sequence** as in the waterfall model: there is **a lot of feedback** from later phases back to earlier ones.

###### WHY WATERFALL FAILS FOR INTERACTIVE SYSTEMS:

Separating design and development often fails for interactive systems, because **specifications change during development**:

- the **context** changes;
- the problem is **better understood during development**;
- **unexpected uses** emerge;
- **new business requirements** arise;
- the **technological base** advances continuously;
- **new ideas** are born.

**Civil engineering vs software**

| Civil engineering | Software |
|---|---|
| Design is hard to predict; requires expensive, creative people | Construction is so cheap as to be almost free |
| Construction is easier to predict, less intellectually qualified, much more manual | All the effort is **design**, so creative and talented people are needed |
| Construction is much more costly and long than design (90% vs 10%) | Creative processes are hard to plan: **predictability is impossible** |

**Iterative design and prototyping** overcome the intrinsic problems of **incomplete requirements**. Prototypes simulate or animate some functions of the intended system (**throw-away, incremental, evolutionary**), and bring **management aspects**: time, planning, non-functional aspects, contracts.

###### AGILE:

> [!example] DEFINITION: AGILE
>A **project management process** that favours **frequent inspection**, **adaptation**, **teamwork and self-organisation**, **rapid release of high-quality software**, and **alignment of development with the client's needs**.

- Agile methods are **adaptive rather than predictive**: they **welcome change**, up to changing themselves.
- Agile methods are **people-oriented rather than process-oriented**: the role of the process is to **support the development team** in its work.

###### AGILE UCD:

The lecture tells the story with Leisa Reichelt's comic *"Waterfall bad, washing machine good"*.

- **Waterfall = bad**: it **assumes you know what you are doing at the start**.
- Designers actually **oscillate between problem and solution** over time: **gather data → analyse data → formulate solution → implement**, repeatedly.
- **Washing machine = good**: the metaphor stands for **iteration**, **early and rapid release**, and **multidisciplinary work**.

**What Agile and UCD each bring**

| Agile practices | UCD practices |
|---|---|
| Agile **sprints** | **UCD** |
| **User stories** | **Iterations** |
| **Pair design/programming** | **Personas** |
| **Close-proximity teams** | **Scenarios** |
| **Early rapid release** | **Contextual research** |
| **Multidisciplinary teams** | **User testing** |

> [!warning] WEAK POINTS OF AGILE ALONE
>The comic's sticky notes mark three weaknesses: **weak on early release**, **weak on end-user involvement**, **weak on multidisciplinary collaboration**. Agile UCD is the attempt to combine the two sets of practices.

**Cycle Zero** — before the iterations begin:

- **Product goals**
- **Shared vision**
- **Contextual research**
- **Personas + scenarios**

**Two loops** — design and development run concurrently:

```mermaid
graph LR
    subgraph RESEARCH["USER-RESEARCH / DESIGN LOOP"]
        I0["Iteration 0<br/>contextual inquiry · task analysis<br/>personas · scenarios"] --> I1["Iteration 1<br/>design"]
        I1 --> I2["Iteration 2<br/>design"]
        I2 --> IN["Iteration n"]
    end
    subgraph DEV["DESIGN / DEVELOPMENT LOOP"]
        D1["Iteration 1<br/>code"] --> D2["Iteration 2<br/>code"]
        D2 --> DN["Iteration n"]
    end
    I1 -->|"user stories"| D1
    D1 -->|"feedback"| I2
    I2 -->|"user stories"| D2
    D2 -->|"feedback"| IN
```

> [!example] DEFINITION: AGILE UCD PRINCIPLES
>- **Involvement, communication, multidisciplinary teams**
>- **Specialisation/skills**
>- **No fine-grained time estimates** for the whole project
>- **Fix time slots — adapt objectives**
>- **Design and develop concurrently**
>- **Two loops**: user-research/design and design/development
>- **Change in objectives and product specification always possible**
>- **Release early and often**

___

###### QUICK RECALL

| Item | Answer |
|---|---|
| Waterfall | Linear sequence of phases |
| Waterfall phases | Requirements → architecture → detailed design → coding → integration → operation |
| Requirements specification | What the system must offer |
| Architectural design | High-level components and relations |
| Detailed design | Modules to implement separately |
| Why waterfall fails | Specifications change during development |
| Civil vs software | Construction cheap in software; all effort is design |
| Iterative design | Overcomes incomplete requirements |
| Prototype types | Throw-away, incremental, evolutionary |
| Agile | Adaptive, people-oriented, frequent inspection |
| Waterfall metaphor | Assumes you know what you are doing at the start |
| Washing machine metaphor | Iterative, early/rapid release, multidisciplinary |
| Cycle Zero | Product goals, shared vision, contextual research, personas + scenarios |
| Two loops | User-research/design; design/development |
| Agile UCD | Agile + UCD practices combined |

___

###### EXAM TRAPS

> [!warning] WATCH OUT
>- **Waterfall is not "wrong" in general**: it fails **for interactive systems** because specifications change.
>- **Agile is adaptive and people-oriented**, not predictive and process-oriented.
>- **Cycle Zero is not the first sprint**: it is the pre-iteration phase with goals, vision, research, personas and scenarios.
>- **Two loops run concurrently**, not sequentially.
>- **Agile UCD fixes time slots and adapts objectives**, not the other way round.