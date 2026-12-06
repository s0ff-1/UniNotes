___

##### IUM — CHAPTER 9: MODES, AFFORDANCES AND SIGNIFIERS

Two classic sources of interaction errors: **hidden state** (modes) and **unclear action possibilities** (affordances and signifiers). Both come from Raskin, Norman and Gibson.

###### TERMINOLOGY (RASKIN):

| Term | Meaning |
|---|---|
| **Content** | The set of information in a system that has meaning and usefulness for the user |
| **GID** (*Graphical Input Device*) | Mechanism to communicate a location or the choice of an object (typically the cursor position) |
| **GID button** | The main button of the GID |
| **Tap** | Pressing and releasing a key or an element on the screen (which returns to its original state) |
| **Click** | Positioning the GID and tapping the GID button |
| **Double-click** | Positioning the GID and clicking twice without moving it between the clicks |
| **Drag, swipe** | Pressing the GID button, moving the GID without releasing it, then releasing it in another location |

> [!example] DEFINITION: GESTURE
>A **sequence of actions completed "automatically" once started**. Examples: typing a common word (e.g. "che"); pressing the **Enter** key; **drag and drop** on a smartphone — place the finger on an object, keep it still (the object is "hooked"), move the finger, lift the finger.

###### MODES:

**Modes manifest in the way an interface responds to gestures.** Given a gesture, an interface is **in a mode** if the **interpretation of that gesture is always the same**; when the gesture is interpreted differently, the interface is in **another mode**.

The **Enter** key can mean "go to a new line", "confirm the input" or "select an item" (in a select), depending on the mode.

> [!example] FLASHLIGHT AND ALARM CLOCK
>- **Flashlight**: a button turns it on and off. If the flashlight is in your pocket, can you say what will happen when you press the button? The interface has **two modes** (on/off): inspecting the control is **not enough**; you must also know the **state of the system**.
>- **Alarm clock**: if the alarm is on, pressing the button deactivates it; if it is off, pressing activates it. In the dark you cannot see the display, so you cannot know the effect of pressing.

**Caps Lock** creates a mode. Users often start writing and notice the error only after a few words, even though a green LED shows the state: the state is **not in the user's locus of attention**. A fix is **immediate feedback in the text field**, or a warning while typing with Caps Lock on.

Modes can be **useful**, because they add **flexibility**, but they can **induce errors**. **Experience does not protect** from mode errors (the expert has acquired habits), and **inexperience does not protect** either.

> [!example] DEFINITION: MODE ERROR
>"Mistakes that occur when a user **misclassifies**, or when the user makes an **erroneous analysis of a situation**." (Norman, 1981)

**Minimising mode errors** (Norman, 1983):

1. **Avoid modes when possible.**
2. Make sure modes are **clearly distinguishable**.
3. Make the commands required in different modes **different**, so that a command entered in the wrong mode **does not produce any effect**.

###### MODE VS MODAL:

> [!example] DEFINITION: MODAL INTERFACE (RASKIN)
>An interface is **modal with respect to a gesture** if:
>- the **current state of the interface is not in the user's locus of attention**, **AND**
>- the interface will respond to the gesture with **one of $N > 1$ possible responses**, depending on the state of the system.

- An interface can be **modal with respect to one or more gestures** and **non-modal with respect to others**.
- It is **non-modal** only if it is **not modal with respect to any possible gesture**.
- A precise measure of how modal an interface is: the **probability that a non-modal gesture is used**, where **0 = fully modal** and **1 = fully non-modal**.
- **Backspace**: generally **not modal**, because it always deletes the character before the cursor; it **becomes modal** when there is an active selection (it deletes the selection instead).

**Mode vs modal**: a **mode** is a state in which the same gesture has a different interpretation; **modal** is a property of the interface with respect to a gesture, and **presupposes at least one mode** for that gesture.

> [!info] "MODAL" IN MOBILE APPS
>In common app language, "modal" also means a **window that blocks the screen** (alert, dialog). This is a special case, to be evaluated against Raskin's definition.
>- **Modal**: iOS "Delete" alert, Android **Material Dialog**, Apple Mail "New message" sheet.
>- **Modeless**: Apple Maps and Google Maps **bottom sheet**, **Picture-in-Picture**, Spotify **mini player**, WhatsApp **quick reply** from notifications.
>- Criterion: **does the gesture on the background still produce the same response?** If not, the interface is modal with respect to that gesture.

**Special modes**

- **Temporary mode**: a mode that **vanishes after use** (e.g. the Word brush, activated with a single click).
- **Quasi-mode**: a mode obtained by **activating and physically holding** a control (e.g. **Shift**, **Ctrl**).

###### NOUN-VERB VS VERB-NOUN:

Actions (**verbs**) are performed on objects (**nouns**):

- **Noun-verb** (object-action): select the **object first**, then the **action**.
- **Verb-noun** (action-object): select the **action first**, then the **object**.

Examples: changing the font — select the text, then choose the font (**noun-verb**); tool palette — select a tool, then use it (**verb-noun**).

| | Noun-verb | Verb-noun |
|---|---|---|
| **Attention** | The object is selected **while it is in the locus of attention**; then attention moves to the action and activates it — **one shift** | Attention moves to the action and selects it; then moves to the object — **two shifts** |
| **Interruption** | Interrupting the action does **not** require another action (cancel/escape): **simplicity and reversibility** | A distraction or unexpected shift causes **mode errors** |

**Mobile verb-noun — "edit mode"**: first shift to the toolbar to activate "Edit"; second shift to the content list to select photos or emails; the user confirms. Problems: **double shift**, **mode error** (if distracted, tapping a photo opens it instead of selecting it), and an **explicit exit** ("Cancel" or "Done").

**Mobile noun-verb — "select mode"**: long-press the object (already in the locus of attention), a menu appears next to it. Advantages: **single shift**, **lower cognitive load**, **immediate reversibility** (tap an empty point to cancel).

> [!info] REDESIGN: ARCHIVING AN EMAIL
>- **Before (verb-noun)**: a fixed "Edit" button in the top bar; the user abandons the reading context to enter an abstract management mode.
>- **After (noun-verb)**: **swipe actions** on the email itself; the object is already in the locus of attention and the action appears where the user is looking.
>- Result: **no attention shifts** and **no mode errors**.

###### AFFORDANCES:

> [!example] DEFINITION: AFFORDANCE (NORMAN)
>"A **relationship between the properties of an object and the capabilities of the agent** that determine how the object can be used." Form, size and appearance can **suggest what an agent can do** with it. The existence of an affordance depends on **both the object and the agent** (whether the agent can perceive how to use the object).

A door with a handle: can it be pushed or pulled? A flat plate suggests pushing; a handle suggests pulling. The **freezer** example: two compartments and controls without signifiers hide which knob controls which compartment.

**Gibson vs Norman**

- **Gibson** (ecological psychology): an affordance is a **property of the environment relative to an animal**, and it **exists independently of whether it is perceived**. Perception guides action: "we perceive to learn, as we learn to perceive" (visual cliff experiment).
- **Norman** (*The Design of Everyday Things*, 1990) adopts the term for **design**, focusing on **what the user perceives**.
- In design practice, "affordance" often ends up meaning "what the user perceives", **mixing two different things**.
- **Norman (2008), "Signifiers, not affordances"** separates them: **affordances are the possible actions**, **signifiers are the cues that communicate them**.
- Design consequence: what matters for the user is the **perceived affordance**, and **signifiers** are how it is communicated.

> [!example] DEFINITION: SIGNIFIER (NORMAN)
>"**Any sign or sound, any perceptible indicator that communicates an appropriate behaviour to a person**." Signifiers guide the user's actions by giving clear indications of what to do with an object (labels, arrows, symbols, visual signals). They make the intended actions **more explicit**, especially when affordances are not immediately evident.

**Signifiers in HCI**: a **perceptible indicator** (visual or auditory) that communicates **which action to perform** on an object. On a **flat screen almost every element offers the same affordance (touch)**, so **signifiers** are what tell the user what can be done.

| | Affordance | Signifier |
|---|---|---|
| **What it is** | A relation between object and agent: which actions are possible | A perceptible indicator communicating which action to perform |
| **Guiding question** | What can be done with the object? | How does the user find out? |
| **Door example** | A handle allows pulling | A "PULL" plate on the handle |
| **Can it exist without the other?** | Yes: possible but invisible (**hidden affordance**) | Yes: can indicate an action that is not possible (**false affordance**) |
| **Can it be wrong?** | No: it exists or it does not | Yes: it can mislead the user |

**The four cases**

| | Affordance present | Affordance absent |
|---|---|---|
| **Signifier present** | **Perceived affordance** | **False affordance** |
| **Signifier absent** | **Hidden affordance** | **No affordance, no signifier** |

- **Hidden affordance**: a push door with no plate or visible handle; the swipe-to-delete gesture in a list with no visual hint.
- **Perceived affordance**: a handle with a "PULL" plate; a button with a label and shadow.
- **False affordance**: a "PUSH" plate on a pull door; an icon or text area that looks clickable but does nothing.
- **No affordance, no signifier**: a blank wall; static text that does not respond to touch and is not marked as interactive.

___

###### QUICK RECALL

| Item | Answer |
|---|---|
| Content | Information with meaning and usefulness for the user |
| GID | Graphical Input Device |
| Tap vs click | Tap = press and release; click = position GID + tap button |
| Gesture | Sequence completed automatically once started |
| Mode | Same gesture, different interpretation depending on state |
| Mode error | User misclassifies the situation (Norman, 1981) |
| Modal (Raskin) | State not in locus of attention + N > 1 responses |
| Fully non-modal | Probability of a non-modal gesture = 1 |
| Backspace | Normally not modal; modal with a selection |
| Temporary mode | Disappears after use (Word brush) |
| Quasi-mode | Held physically (Shift, Ctrl) |
| Noun-verb | Object first, then action |
| Verb-noun | Action first, then object |
| Noun-verb advantage | One attention shift; reversible |
| Verb-noun risk | Two shifts; mode errors |
| Affordance (Norman) | Object properties + agent capabilities |
| Affordance (Gibson) | Environmental property, independent of perception |
| Signifier | Perceptible cue communicating the action |
| Hidden affordance | Action possible but not signalled |
| False affordance | Signalled action not possible |

___

###### EXAM TRAPS

> [!warning] WATCH OUT
>- **Mode ≠ modal**: a mode is a state; modal is a property relative to a gesture.
>- **A modal interface must have $N > 1$ responses** and the state must be **outside the locus of attention**.
>- **Backspace is usually non-modal** — the selection case is the exception.
>- **Noun-verb is preferred for frequent, quick actions**; verb-noun remains suitable for complex tasks.
>- **Affordance is not a signifier**: affordance = possible action; signifier = cue that communicates it.
>- **Hidden affordance vs false affordance**: hidden = real action, no cue; false = cue, no real action.