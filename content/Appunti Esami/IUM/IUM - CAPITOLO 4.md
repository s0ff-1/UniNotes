___

##### IUM — CHAPTER 4: PROTOTYPING

A prototype is a **model of an interactive system** that simulates or animates **some** aspects, features or functions — **but not all**. Prototyping is how design ideas become testable artefacts, from paper sketches to high-fidelity interactive simulations.

###### WHY PROTOTYPE:

The purpose is **envisionment: making ideas visible** — generating new ideas, evaluating them within the design group, and testing them with users. Tools and techniques are chosen according to:

- the **stage of design** (early, intermediate, advanced, final);
- the **intended audience** (designers, test users, clients, management…).

> [!warning] THE CLASSIC ERROR
>Focusing on the **user interface before focusing on the task** the user has to accomplish.

Prototypes are used to **test and validate a concept/idea**, to **learn**, and to test an **initial, intermediate or final** version. The prototype must be realistic **only for the aspects under test**, and the evaluation conditions must be similar to those expected for the final interface.

###### THREE APPROACHES:

| Approach | Meaning |
|---|---|
| **Throw away** | The knowledge is used, the prototype is **discarded** |
| **Incremental** | Functions are **added one at a time** to the prototype |
| **Evolutionary** | A prototype is the **base for the next one**, which improves it |

###### THE ITERATIVE CYCLE AND HILL CLIMBING:

Designers are not infallible: the first design will not be perfect, so prototyping is **iterative**.

```mermaid
graph LR
    D["DESIGN"] --> P["PROTOTYPE<br/>(evolutionary)"]
    P --> V{"VALIDATION"}
    V -->|"ok"| E["END"]
    V -->|"nok"| R["REDESIGN"] --> D
```

Best practice with pitfalls: **understand what is wrong**, **hypothesise how to improve**, and **have a good starting point**.

> [!info] HILL CLIMBING
>Iterative design is like **hill climbing**: you improve step by step, but you can get stuck on a **local maximum**. Reaching a higher peak may require **going downhill first** (from B to A, then up through C, D to E). The trap is refusing a temporarily worse design.

**Potential problems**

- **Time**: prototypes take time; if discarded, it can *seem* wasted. Use **rapid prototyping**, but do not rush the **evaluation**.
- **Planning**: it is hard to plan a design process with prototyping and to estimate its costs; it complicates **negotiation between client and designer**.
- **Non-functional characteristics**: **security, reliability, response time** are often sacrificed in the prototype.
- **Design inertia**: an initial wrong decision is never revised (see hill climbing).
- **Symptoms vs causes**: understand the **causes** of problems, not only detect the symptoms.

###### THE FIDELITY SPECTRUM:

**Fidelity** is the degree of realism of a prototype. The lecture places techniques on a two-dimensional chart: **fidelity (realism)** on the vertical axis, **time** on the horizontal axis.

```mermaid
graph LR
    S["STORYBOARDS<br/>…user tasks"] --> L["LOW-FI PROTOTYPE<br/>…user interactions"]
    L --> M["MED-FI PROTOTYPE<br/>…visual design"]
    M --> H["HI-FI PROTOTYPE<br/>…usability details"]
    H --> F["FINAL PRODUCT<br/>controlled experiments"]
```

Around the progression: **informal user involvement**, **structured critiques**, **controlled experiments**; **Wizard-of-Oz** spans from low-fi to hi-fi.

Techniques listed: **sketches, maps, low-fidelity (paper) prototypes, video prototypes, medium-fidelity prototypes, high-fidelity prototypes**.

###### LOW FIDELITY: PAPER PROTOTYPES:

A **paper prototype** is a **hand-drawn mock-up of the user interface**, usually on multiple sheets of paper of varying sizes. It is the classic way to start using an application **months before implementing it**.

**Key features**

- **Interactive paper mock-up**: sketches of screen appearance; paper pieces represent **windows, menus, dialog boxes**.
- **Interaction is natural**: pointing with a finger = mouse click; writing = typing.
- **A person simulates the computer**: putting down and picking up pieces, writing responses on the "screen", describing effects that are hard to show on paper.
- **Low fidelity in look & feel**, but **high fidelity in depth**: the person simulates the **backend**.

**Materials**: paper and transparent paper, pens and markers, Post-It notes, glue, scotch tape, scissors, photocopies, **UI stencils**, reusable UI components, printouts of screenshots.

**Why paper prototyping works**

- **Faster to build**: sketching is faster than programming.
- **Easier to change**: changes between user tests, or even *during* a test; no code investment — everything is thrown away **except the design**.
- **Focuses attention on the big picture**: the designer does not waste time on details; the customer makes more **creative suggestions** instead of nitpicking.
- **Non-programmers can help**: "only kindergarten skills are required".

**How to test a paper prototype**

| Role | Task |
|---|---|
| **"Computer" actor** (human computer) | Simulates the prototype; gives **no feedback** that the computer would not give |
| **Facilitator** (administrator) | Presents interface and tasks; encourages the user to **think aloud**; keeps the test on track |
| **Observer** | **Keeps their mouth shut** and **takes copious notes** |

The human computer changes sheets when the user clicks or touches a widget.

**What you can and cannot learn**

| Can learn | Cannot learn |
|---|---|
| **Conceptual model** — do users understand it? | **Look** — colour, font, whitespace, etc. |
| **Functionality** — does it do what is needed? Missing features? | **Feel** — efficiency issues |
| **Navigation and task flow** — can users find their way? Are information preconditions met? | **Response time** |
| **Terminology** — do users understand labels? | **Are small changes noticed?** Even the tiniest change to a paper prototype is clearly visible |
| **Screen contents** — what needs to go on the screen? | **Exploration vs deliberation** — users are more deliberate with paper, they explore/thrash less |

**Practical rules (Paper prototyping II)**

- Draw with a pen on paper, **quickly**, and be ready to **throw it away and redo it**.
- Draw labels, buttons and other widgets, respecting the **proportions of the real interface**, without over-caring about aesthetics: you lose no time and the user stays focused on the **task**.
- Mix drawings, photos, photos of widgets, photocopies, Post-Its and transparencies; cut and paste; reuse already drawn parts.
- What it allows testing: **interaction, navigation, workflow, terminology, functionality**.

> [!warning] MYTHS — AND ANSWERS
>- *"I can't draw"* → It doesn't matter: we evaluate the **idea behind the UI**, not the drawing.
>- *"Let's use a wireframe tool (Balsamiq)"* → **No** (in this course): it makes you focus on positions, margins and alignments.
>- *"Other tools are better"* → They look too "real", require too much attention to detail, and are often **only evolutionary** (you don't want to start over) — bad in early phases.
>- *"Let's draw mock-ups on a blackboard"* → No: we want to **test them with users**.
>- *"Users behave differently than with the real system"* → Research shows the contrary: **low fidelity is fine**.
>- *"They are not professional"* → They are not **aesthetically polished**; professionalism means **involving users from the start**.
>- *"You cannot prototype interactivity"* → Most UIs are **point & click**.

###### MEDIUM FIDELITY:

- Also known as **"mock-ups"** or **"wireframe interface"**.
- Design of a **single screen or a set of connected screens** (following a task).
- **"Wavy" or imprecise drawing** inspired by hand drawing: it conveys that the design is still **preliminary**.
- Mostly **grayscale** (or black and white).
- Usually **static information** (predefined pages only).
- May suggest the **user device**.
- Built with UI design libraries, stencils and tools such as **Figma, Balsamiq, Moqups**.

**Computer prototypes** are interactive software simulations: they render the UI, accept some user input and respond by **switching pages**. They can be medium- or high-fidelity in **look & feel**, but are **low-fidelity in depth** — in paper prototyping the human operator knows the algorithms.

> [!warning] TOOLS' DRAWBACKS
>- **Click, not interact**: no text entry, no data entry, no real selection of listed data; widgets are not active.
>- **Paths are static**.
>- The tester is engaged in a **"hunt for the hotspot"**, looking for the few widgets that really click.
>- Good for testing **understanding of the UI and the workflow**, **not** the UI behaviour.

###### HIGH FIDELITY:

High-fidelity prototypes **look like the real thing**: widgets behave realistically, but it is still an **illusion**. They are actual computer applications with final-looking layout, colours and graphics, built with design prototyping tools or real application code.

- **Much more expensive** to build.
- **More time on graphic design than interaction design.**
- When tested, people mostly comment about **colours, fonts…**: the representation communicates **"finished"**.
- They can be **semi-interactive**.
- Tools (no-code): **InVision, Figma, Webflow, Principle, Froont**.

**What you can learn**

- **Screen layout**: is it clear, overwhelming, distracting, complicated? Can users find important elements?
- **Colours, fonts, icons**: are they well chosen?
- **Interactive feedback**: do users notice and respond to status-bar messages, cursor changes, other feedback?
- **Efficiency issues**: are controls big enough? Too close together? Is the scrolling list too long?

###### WIZARD OF OZ:

> [!example] DEFINITION: WIZARD OF OZ
>A **software simulation with a human in the loop** to help: the "**man behind the curtain**" simulates machine behaviour with a **human operator**, usually but not always hidden. It is used to **fake a technology** or **fill in for missing functionality**, often to simulate **future technology** (speech recognition, learning).
>The Wizard may be hidden or visible, but **must always be revealed, at least at the end**.

**Goal**: test an application that is *really complete* — finalised user interface, finalised algorithms, including stuff that cannot yet be implemented — **without actually writing the code**, except for a semi-interactive "dumb" prototype.

**Implementing a Wizard-of-Oz prototype**

1. Choose supported **tasks and scenarios**.
2. Create **UI mock-ups**: implement part of the system and leave **"hooks"** for the Wizard's actions.
3. Implement a **back-office interface** for the Wizard.
4. Define **"rules of behaviour"** for the Wizard: when to respond and how (the "algorithm").

**Benefits**

- Faster and cheaper than most interactive prototypes.
- More "real" than paper prototyping.
- Creating **multiple variations** is easy.
- Identifies bugs and issues with the current design.
- Can envision applications that are **difficult to build**.
- Playing Wizard allows a **better understanding of algorithmic requirements**.

**Risks**

- May be **over-optimistic**: speech recognition that always works, super-intelligence that will never exist.
- **Wizard behaviour is difficult**: must take into account system limitations, emulate the expected response, and stay within acceptable **timing**.
- Needs **at least two researchers**.

___

###### QUICK RECALL

| Item | Answer |
|---|---|
| Prototype | Model simulating some, not all, aspects of a system |
| Throw-away | Knowledge kept, prototype discarded |
| Incremental | Functions added one at a time |
| Evolutionary | Each prototype is the base for the next |
| Hill climbing | Local maximum; may need to go downhill first |
| Low fidelity | Paper, look & feel poor, depth high |
| Med fidelity | Wireframe/mock-up, grayscale, static, visual design |
| High fidelity | Final-looking, expensive, comments on colours/fonts |
| Paper roles | Computer actor, facilitator, observer |
| Wizard of Oz | Human simulates the machine |
| WoZ requirement | Must be revealed at the end; ≥ 2 researchers |
| Design inertia | Never revising an initial wrong decision |

___

###### EXAM TRAPS

> [!warning] WATCH OUT
>- **Low fidelity ≠ low usefulness**: paper prototypes are low in look & feel but **high in depth**.
>- **Paper prototypes cannot test** colours, fonts, whitespace, response time or efficiency.
>- **Medium fidelity is static**; high fidelity is interactive and looks final.
>- **Wizard of Oz is not a paper prototype**: it uses a real UI with a **human simulating the unseen algorithms**.
>- **WoZ risks**: over-optimism, inconsistent wizards, timing, and the need for at least two people.
>- **Iteration is not monotonic**: hill climbing explains why a temporarily worse design can be the right move.