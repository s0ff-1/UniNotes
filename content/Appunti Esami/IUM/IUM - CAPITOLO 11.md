___

##### IUM — CHAPTER 11: MOBILE APP STYLES AND PRODUCTIVITY APPS

Apple's guidelines classify mobile apps into **productivity**, **utility** and **immersive**. The criterion is **how much information the app shows and how much interaction it requires**. Today's apps are often **hybrid**: ask which style prevails **in each screen**.

###### THE THREE STYLES:

| | Productivity | Utility | Immersive |
|---|---|---|---|
| **Goal** | Perform a task on detailed data | Read essential information | Live an experience |
| **Information** | Detailed, little per screen | A lot, shallow | Rich, shown in a particular way |
| **Interaction** | A lot | Little | Continuous |
| **Navigation** | Hierarchical, one screen per level | Flat: lists and preferences | Full-screen environment |
| **Controls** | Standard | Standard | Own |
| **Example** | Mail | Weather | Videogame, augmented reality |

###### PRODUCTIVITY APPLICATIONS:

> [!example] DEFINITION: PRODUCTIVITY APPLICATION
>An app that lets the user perform tasks based on the **organisation and manipulation of detailed information**. The user has a **precise goal** (e.g. read, sort and answer email messages); the **UX is task-focused**; information is organised **in depth**, with **little per screen** and **much interaction**.

**Hierarchical data**

Typical interaction: organise the list; add and remove elements; **descend to successive levels of detail** and then perform operations on the chosen level. Recurring patterns: **master–detail list**, **tab bar**, **back button**. **Each level has a screen**: the user must always know **where they are** and **how to go back**.

The **mail** example has four levels:

```mermaid
graph LR
    A["1. Account<br/>choose account"] --> B["2. Folders<br/>Inbox, Sent…"]
    B --> C["3. Message list<br/>sort, search, delete"]
    C --> D["4. Message<br/>read, reply, forward"]
```

The **back button** goes up **one level at a time**: descending shows more detail, ascending returns to the list.

**UI for productivity apps**

- **One view per level**.
- **Simple, clean interface** with **standard controls**.
- Emphasis on **information and the task**, not on the environment or the experience.
- **Preferences** to reduce information and repetitive choices.
- **Task-support functions**: search, undo, **autosave**.

###### UTILITY APPLICATIONS:

> [!example] DEFINITION: UTILITY APPLICATION
>A **simple task that requires little input** from the user: reading essential information about something, or **checking the state of something**. There is **no or little hierarchical structure**. Example: **weather forecast**. **Much information, little interaction.**

**Lists in utility apps**: one or more lists, **not hierarchically linked** (e.g. weather in several cities). Interaction: reading information, changing settings or the **data source**.

**Preferences**: frequent changes to configuration (add a city, show or hide minimum temperatures); preferences must be editable **from inside the application**, so the user **does not leave the app** — this avoids the interruption caused by **system settings**.

> [!info] UTILITY TODAY: INFORMATION AT A GLANCE
>**Widgets**, **notifications** and **smartwatch complications** are **utility apps in miniature**. Information must be readable **in one second, without opening the app**. The full app is for details and preferences. Design the **essential view first**, then the details.

###### IMMERSIVE APPLICATIONS:

> [!example] DEFINITION: IMMERSIVE APPLICATION
>An app for tasks that **present a particular environment**, **do not show large amounts of text**, and **require the user's continued attention**. Examples: **videogames, augmented reality, camera, video playback, navigation**. Characteristics: **rich environments**, **full screen**, focused on **the content and the experience of that content**.

An immersive app **does not use standard controls**: it **creates its own**. Finding the controls and discovering how they work is **part of the experience**. It often uses large amounts of information, but shows it in a **particular way tied to the context**.

**Own controls: benefits and costs**

| Benefits | Costs |
|---|---|
| Experience **coherent with the content** | It must be **learned**: a tutorial or onboarding is needed |
| **Greater involvement** | **Accessibility is harder** (e.g. with screen readers) |
| **Recognisable identity** | **Inconsistent with other apps** on the platform |

###### PRODUCTIVITY APPS AND MODES:

Productivity apps are **task-focused**: mail, social, home banking. Typical tasks **create and manipulate objects** (posts, messages, contacts, phone calls, bank transactions).

**Typical structure**: a **list of objects**, **hierarchical levels** (an **n-ary tree**), and **tasks on the objects** (archive, delete, reply…).

**Gmail example**

- **List of conversations**.
- **Tap** on a conversation opens a **new view** with the list of its messages (**navigation down the tree**).
- **Swipe** acts on a conversation (archive, mark as read/unread).
- **Tap the pencil button** writes a new message.

**Detail view**: the child view has the **back button** at the top left; the **message is the object**, the actions (archive, delete, more) are in the top bar — **noun-verb**; at the bottom, **quick replies** for the most frequent action.

> [!example] DEFINITION: MODE (RECAP)
>A **state of the system in which the same input produces different effects**. A **mode error** occurs when the user acts believing they are in another state (e.g. Caps Lock). If the user is **interrupted or distracted**, they forget the state and the error becomes likely. **Reduce modes, or make them evident.**

**Hierarchical vs modal views**

| | Hierarchical view | Modal view |
|---|---|---|
| **Enters** | From **right to left** | From **bottom to top** |
| **Relation to previous view** | It is a **lower level** | **No hierarchical relation** |
| **Closes** | With **"back"**: returns to the **parent** view | By **sliding down**: returns to the previous view |
| **Used for** | **Exploring objects** and their details | **Adding a new object** |
| **Introduces a mode?** | **No** | **Yes**: you can only do that one thing |

These are **iOS conventions**; on Android there is also the **system back**.

**Noun-verb is the typical approach** in a productivity app: first the **object**, then the **action** — swipe to archive, tap to delete, tap to open. The **object's animation** shows that the action happened.

**Noun-verb vs verb-noun**

- **Noun-verb**: choose the object (the conversation) → perform the action (swipe to archive). **No intermediate state, no mode.**
- **Verb-noun**: choose the action (archive) → the system **waits for an object** (a mode) → choose the object. If interrupted in the intermediate state, the user may forget it: **mode error**.

> [!info] WHY NOUN-VERB IS PREFERABLE ON MOBILE
>- The user's **attention is reduced** and the app is used in **gaps of time**.
>- The user can be **interrupted asynchronously**.
>- The user does **not know or remember the system state**, which may be outside their locus of attention.
>- **Noun-verb creates no mode**, so there are **no mode errors**.
>- It is preferable for **frequent, quick actions**; **verb-noun remains suitable for complex tasks**.

**Feedback**

- **Success of a simple action**: the **animation of the object** is already feedback; no alert is needed.
- **Destructive action**: prefer a **non-blocking message with Undo** rather than a confirmation, which would itself be a **mode**.
- **Negative outcome** (e.g. a failed send): **explicit feedback** is required.

**View stack animation**: the child view **enters from the right** and overlaps the parent; it has the **back button** at the top left; "back" makes it **slide right**, revealing the parent; views are **stacked — last in, first out**. This is an **iOS convention**; on Android there is also the system back.

**Adding an object — verb-noun**: pressing **"Compose"** (pencil icon) opens a **modal view**; the user is **in a mode** where they can only write an email. Modal views **rise from the bottom** and cover the previous view partly or completely.

**Closing the modal**: pressing **Send** makes the modal **slide down**, revealing the previous view; a **new element appears in the list with an animation** — this is already feedback, so no alert is needed if the outcome is positive. If sending **fails**, the outcome must be communicated **explicitly**.

**Hierarchical views inside a modal**: adding an object may require several steps, so several views. Inside the modal, **hierarchical views** are used; at the end the **whole modal closes** and the view underneath shows the result.

**Default view**: many smartphone apps start from the **root view** of the tree. Together with **noun-verb**, this favours **speed, simplicity and fewer errors**. On return from the background, the app should instead **restore the view where the user was**. Examples: Gmail, WhatsApp, Telegram, Google Drive, alarm, contacts, BancoPosta.

| Operation | Paradigm | View | Mode? | Feedback |
|---|---|---|---|---|
| **Navigate the tree** | Noun-verb | Hierarchical (from the right) | No | View animation |
| **Archive or delete** | Noun-verb | The same view | No | Animation, with **Undo** |
| **Add an object** | Verb-noun | Modal (from the bottom) | **Yes** | New element in the list |

___

###### QUICK RECALL

| Item | Answer |
|---|---|
| Three app styles | Productivity, utility, immersive |
| Criterion | Amount of information and interaction |
| Productivity | Detailed data, task-focused, deep hierarchy |
| Utility | Essential info, little input, flat lists |
| Immersive | Rich environment, continued attention, own controls |
| Productivity navigation | One screen per level, master–detail, back |
| Utility today | Widgets, notifications, watch complications |
| Immersive controls | Own controls; discoverable as part of experience |
| Productivity tree | List of objects, n-ary hierarchy, tasks |
| Gmail detail actions | Top bar, noun-verb |
| Hierarchical view | Enters from right, back returns to parent |
| Modal view | Enters from bottom, no hierarchy, creates a mode |
| Noun-verb | Object then action; no mode |
| Verb-noun | Action then object; intermediate mode |
| Destructive action feedback | Non-blocking message with Undo |
| Compose | Verb-noun, modal view, rises from bottom |
| Default view | Root of the tree; restore the last view from background |

___

###### EXAM TRAPS

> [!warning] WATCH OUT
>- **Productivity ≠ utility**: productivity manipulates detailed data; utility shows essential information.
>- **Utility lists are not hierarchical**; productivity levels are.
>- **Immersive apps deliberately use non-standard controls**; that is a cost (learning, accessibility) and a benefit (identity, involvement).
>- **Hierarchical view = right-to-left + back to parent**; **modal view = bottom-up + creates a mode**.
>- **Adding an object is verb-noun and modal**; **acting on an object is noun-verb and modeless**.
>- **A confirmation dialog is itself a mode**: for reversible actions, Undo is better.