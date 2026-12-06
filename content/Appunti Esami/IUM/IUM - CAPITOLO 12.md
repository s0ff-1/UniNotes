___

##### IUM — CHAPTER 12: DESIGN PATTERNS AND DARK PATTERNS

Design patterns are the **shared language** of designers: recurring problems and their recurring solutions. Their counterpart is the **dark pattern**, a design that deliberately works **against** the user's interest.

###### WHAT A DESIGN PATTERN IS:

Design patterns were first used in **architecture**. The idea was introduced by **Christopher Alexander**, who defined a pattern as:

> [!example] DEFINITION: DESIGN PATTERN (ALEXANDER)
>"Each pattern describes a **problem that occurs over and over again** in our environment, and then describes the **core of the solution** to that problem, in such a way that you can use this solution **a million times over, without ever doing it the same way twice**."

- Patterns are a way to **communicate common design problems and related solutions**: they are **recurring solutions that solve common design problems**.
- They are **not too general and not too specific**: the solution must be reusable "a million times over" without being identical.
- They are a **shared language**: standard reference points for designers; mentioning a pattern's name carries much more meaning than the name alone; they are **readable by non-experts**.

###### PATTERNS IN HCI:

Each user interface is unique and has its own goals and data, but this **does not mean we should force users to learn new conventions**. With **UI design patterns**, we can **accelerate users' understanding** of the interface.

**Common web UI patterns** (from ui-patterns.com): **accordion menu, dropdown menu, cards, breadcrumbs, the hamburger**.

**Design patterns in (Android) mobile apps**: **toolbar, app bar, tabs, navigation drawer, scrolling and paging**.

> [!info] WHY PATTERNS WORK
>A pattern is **not a template**: it encodes a **problem + the core of a solution**, so it can be adapted to the context without forcing identical interfaces.

###### DARK PATTERNS:

> [!example] DEFINITION: DARK PATTERN
>**Deceptive designs that go against users' best interests.** The term was coined in **2010 by Harry Brignull**, a design practitioner, to include all those designs **deliberately adopted to promote choices that are not in the user's best interest**.

Brignull published a gallery of deceptive designs on **deceptive.design**.

> [!warning] TERMINOLOGY
>Many organisations are moving away from oppressive terminology in computer science (e.g. from "master/slave" to "parent/child", from "blacklist" to "block list"). In the case of "dark patterns", the association of "dark" with harm is **problematic**: it may reinforce the racist heuristic of viewing people with darker skin tones as evil (the **"bad is black" effect**). Alternative name: **deceptive designs**.

###### THE ATTENTION ECONOMY:

Why is digital well-being undermined by contemporary technology? Most tech companies adopt a business model called the **"attention economy"**:

- our **attention is transformed into a currency**;
- we **"pay" for a service with the time we spend on it**;
- tech companies may **sell our attention** (and sometimes our data) to advertising companies.

The model is convenient: **Alphabet** (Google) is worth about **$1 trillion**; **Meta** (Facebook, Instagram, WhatsApp) about **$700 billion**.

###### ATTENTION-CAPTURE DAMAGING PATTERNS (ACDP):

> [!example] DEFINITION: ATTENTION-CAPTURE DAMAGING PATTERN
>A **recurring pattern in digital interfaces** that a designer uses to **exploit psychological vulnerabilities and capture attention**, often leading the user to **lose track of their goals, lose their sense of time and control, and later feel regret**. The goal is to **maximise continuous usage, daily visits and interactions** (clicks, shares, likes). They make users more likely to return and click on similar rewarding content, creating a **"trap"** for the user that enables the stakeholder's goal.

**Strategies**

- ACDPs typically **automate processes and functions**, reducing the need for autonomous decision-making.
- **Paradoxically, they can improve the usability of a platform.**
- They exploit **psychological vulnerabilities**: **variable reward**, **immediate gratification**, and others.
- They exploit **cognitive biases**: a **cognitive bias** is a **systematic error in thinking** that occurs when people process and interpret information, and it affects decisions and judgments.
- What we perceive as true **depends on the context** in which we see it (e.g. the **Checkershadow illusion**).

**Techniques**

- **Notifications** (vibrations, flashing LEDs) mimic **danger signals** we experience offline.
- The possibility of new comments or likes keeps us in a **persistent state of alert** (**variable reward**).
- Every comment or "like" gives the brain a **dose of dopamine**, prompting **social comparison** (**social influence**).
- Technology offers a **mix of old and new content** each time — the same mechanism used by **slot machines**.

**Impacts**

- They promote **digital addiction**.
- They undermine **attention and productivity**.
- They undermine the **sense of agency and self-control**.
- They produce a **later sense of regret**.

**Examples**

| Pattern | How it works |
|---|---|
| **Guilty-pleasure recommendations** | Based on previous interactions (**content-based**) or preferences of similar users (**collaborative filtering**). Useful if the platform's goal matches the user's goal (**value-alignment problem**); otherwise a trap exploiting **variable reward** |
| **Neverending autoplay** | A new video plays automatically when the current one ends; there is **no point to stop and reflect**, and the autoplay option is hidden or absent. It prolongs sessions and **reduces autonomy** |
| **Casino pull-to-refresh** | Swiping down triggers an **animated reload** that may or may not reveal new appealing content; users refresh compulsively, **like slot machines** (variable reward) |
| **Infinite scrolling** | As the user scrolls, **more content loads automatically**; it lowers the effort to browse and promotes **endless sessions** (variable reward) |

___

###### QUICK RECALL

| Item | Answer |
|---|---|
| Design pattern (Alexander) | Recurring problem + core of its solution |
| Pattern scale | Not too general, not too specific; reusable |
| Pattern value | Shared language; readable by non-experts |
| Web patterns | Accordion, dropdown, cards, breadcrumbs, hamburger |
| Mobile patterns | Toolbar, app bar, tabs, navigation drawer, scrolling/paging |
| Dark pattern | Deceptive design against the user's interest |
| Coined by | Harry Brignull, 2010 |
| Alternative name | Deceptive designs |
| Attention economy | Attention as currency; time as payment |
| ACDP | Exploits vulnerabilities to capture attention |
| ACDP goal | Continuous usage, daily visits, interactions |
| Variable reward | Unpredictable reward keeps the user coming back |
| ACDP impacts | Addiction, lost productivity, loss of agency, regret |
| Recommendations | Content-based / collaborative filtering |
| Value alignment | Platform goal vs user goal |
| Autoplay | No stopping point; reduces autonomy |
| Pull-to-refresh | Animated reload; slot-machine effect |
| Infinite scroll | Automatic loading; endless sessions |

___

###### EXAM TRAPS

> [!warning] WATCH OUT
>- **A pattern is not a fixed template**: it is a **problem + the core of a solution**, adaptable to context.
>- **Dark patterns are deliberate**, not accidental usability flaws.
>- **"Deceptive designs" is the alternative name**; the term "dark" is criticised for the "bad is black" association.
>- **Variable reward** is the key mechanism shared by autoplay, pull-to-refresh and infinite scroll.
>- **Recommendations are not inherently dark**: they become a trap when the **platform goal does not align** with the user's goal.