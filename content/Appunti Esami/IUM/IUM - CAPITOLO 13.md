___

##### IUM — CHAPTER 13: ANDROID INTERFACES AND MATERIAL DESIGN

Android design guidance is summarised in **seven principles**, which map closely onto **Nielsen's heuristics**. **Material Design** is Google's design system that implements them through surfaces, components and a colour system.

###### THE SEVEN ANDROID PRINCIPLES:

| Principle | Sub-principles |
|---|---|
| **1. Exploit the user's knowledge** | Standard widgets, standard gestures, metaphors |
| **2. Discoverability** | Do not hide controls |
| **3. Action and reaction** | Direct manipulation, feedback |
| **4. Memory** | Select instead of remember |
| **5. User in control** | Where am I, back, cancel, progress bars, undo |
| **6. Personalisation** | Learn preferences, suggest, default values, allow customisation |
| **7. Consistency** | Same gesture same action, avoid modes, same function same widget, themes |

**1 — Exploit the user's knowledge.** Standard widgets are already familiar: buttons, switches, dialogs and action bars behave in known ways; prefer platform widgets to invented controls. Standard gestures — **touch, double touch, drag, swipe/fling, pinch open/closed** — have shared meanings: touch selects, drag moves or scrolls. **Metaphors** with known objects make the function obvious (a switch has two positions, on and off).

**2 — Discoverability.** Important controls must be **visible**, not hidden behind menus or little-known gestures. Frequent actions stay in view; rare ones can go in the **overflow menu**. If a gesture is the only way, it must be made **discoverable** (hints, animations).

**3 — Action and reaction.** **Direct manipulation**: the user acts directly on objects on the screen, as with real objects (e.g. sliding the unlock cursor); objects react immediately and in proportion to the gesture. **Feedback**: every action gets a visible reaction (animation or state change), confirming that the system understood and avoiding uncertainty; it must be **proportionate** to the action.

**4 — Memory.** **Select instead of remember**: better to choose from a list than to remember and type; lists, selectors and suggestions reduce the load on memory. This corresponds to the heuristic **"recognition rather than recall"**.

**5 — User in control.** The user must always know **where they are**: the **top app bar** shows the title and actions of the current screen, consistently. **Back**: *chronological back* retraces screens in reverse order of visit; **upward navigation** climbs the app hierarchy — the two paths **do not always coincide** and must be designed carefully (view stack, Chapter 11). **Cancel**: every window or operation must offer a **clear way out**; cancel closes without consequences. **Progress bars**: show the progress of long operations; **determinate** if the duration is known, **indeterminate** if not; allow cancelling if possible. **Undo**: undoing an action already performed is better than asking for confirmation first; typically a **non-blocking message with an Undo button**, which reduces anxiety and **does not create a mode**.

**6 — Personalisation.** The app **learns from the user's choices** and uses them to reduce work (frequent contacts appear first); **suggestions** shorten input and are particularly useful with the on-screen keyboard; **default values** choose the most probable value for the user but leave the last word to them; **allow customisation** (wallpaper, order, settings) so the app feels theirs, while remaining consistent with the system (themes, dynamic colours). Privacy: use data **transparently** and give control to the user.

**7 — Consistency.** **Same gesture, same action**: a gesture must always produce the same effect, throughout the app and across apps (swiping sideways must not archive in one list and delete in another). **Avoid modes**; if a mode is needed, make it **evident and easy to leave** (multiple selection shows a contextual bar). **Same function, same widget**: the same function must look and behave the same. **Themes** change colours and style **without changing behaviour**; light and dark themes keep the same elements in the same positions.

**Mapping to Nielsen's heuristics**

| Android principle | Nielsen heuristic |
|---|---|
| Exploit the user's knowledge | Consistency and standards; match with the real world |
| Discoverability | Visibility and recognition |
| Action and reaction | Visibility of system status |
| Memory | Recognition rather than recall |
| User in control | User control and freedom |
| Personalisation | Flexibility and efficiency of use |
| Consistency | Consistency and standards; error prevention |

> [!info] WHAT CHANGED WITH MATERIAL DESIGN 3
>- **Standard widgets**: updated top app bar, navigation bar and **navigation rail** for large screens.
>- **Standard gestures**: a dedicated page for touch, long press, drag, scroll, pinch.
>- **Selection**: switches, checkboxes and multiple selection revised.
>- **Lists**: updated guidelines on item actions and selection.
>- **Where am I**: top app bar with title, navigation and screen actions.
>- **Back**: system back gesture with **predictive back** preview.
>- **Progress bars**: linear and circular, determinate and indeterminate.
>- **Themes**: dark theme and **dynamic colour** (Material You) derived from the wallpaper.

###### MATERIAL DESIGN:

> [!example] DEFINITION: MATERIAL DESIGN
>Google's **design system for coherent interfaces across apps and platforms**. It was born in **2014 with Android 5.0 (Lollipop)**, then evolved into **Material Design 2 (2018)** and **Material Design 3 (2021, Material You)**.

**The three principles**

- **Material is the metaphor**: surfaces and shadows behave like **sheets of paper**.
- **Bold, graphic, intentional**: colour, typography and space are chosen **with a purpose**.
- **Motion provides meaning**: animations **explain what is happening**.

**Surfaces and elevation**: elements are **surfaces**, like sheets of paper at different heights; **elevation and shadow** indicate **hierarchy and importance** (top app bar, floating action button, card).

###### LISTS AND CARDS:

| | List | Card |
|---|---|---|
| **Content** | **Homogeneous**: the same type of elements | **Heterogeneous**: image, text and actions |
| **Typical use** | Quick scanning and comparison | Exploring rich content |
| **Density** | High | Lower |
| **Example** | Inbox, contacts | Trips, recommended books |

- **Lists**: several rows in a **vertical layout**, like a single continuous element; **one-, two- or three-line rows**, with leading and trailing elements (avatar, icon, action); suitable for **homogeneous elements** to scroll and compare; actions and selection on the row via **swipe** or **long press**.
- **Cards**: a sheet containing **related, unique data**; suitable for **heterogeneous content** (photo, text, actions together); each card is an **entry point to the detail**.

###### ALERTS AND BOTTOM SHEETS:

| | Alert | Bottom sheet |
|---|---|---|
| **Who starts it** | **The system** | **The user** |
| **Interruption** | High: **blocks interaction** | Lower: closes by tapping outside |
| **Purpose** | **Critical decision** | **Choice among related actions** |
| **Example** | Discarding a draft | Sharing a file |

- **Alerts (dialogs)** inform about **critical situations** and require a **decision**; they are **generated by the system**; they **block interaction**, so they **create a mode**; use **short text and specific buttons** ("Discard", not "OK"); if the action is reversible, prefer **Undo**.
- **Bottom sheets** present a set of **actions requested by the user**; they **rise from the bottom** and are **modal views**; unlike alerts, the **initiative is the user's** and the interruption is **smaller**.

###### COMPONENTS OVERVIEW:

| Group | Components |
|---|---|
| **Content and actions** | Card, lists, buttons, **FAB** |
| **Supplementary surfaces** | Bottom sheet, **side sheet** |
| **Navigation** | Tabs, **top app bar**, **bottom app bar**, **navigation bar** |
| **Transitions** | Forward/back, lateral |

**Content and actions**

- **Card**: shows content and actions on a **single topic**; entry point to detail or navigation; can be arranged in a **grid, vertical list or carousel**; content: title, text, dividers, media, icons, images, buttons; the whole card can be a **single large target**.
- **Lists**: **vertical, continuous indexes** of text and images; help find a specific element and act on it; order **logically** (alphabetical or numerical); three sizes: **one, two or three lines**; short, easy-to-scroll items; icons, text and actions in a **coherent format**; align visual elements to the **leading edge**.
- **Buttons**: communicate the actions the user can perform; containers with **fully rounded corners**, wide enough for the label; used in dialogs, modal windows, forms, cards, toolbars; **too many buttons** disturb the visual hierarchy; the optional icon goes on the **leading side**, before the label.
- **FAB (Floating Action Button)**: the **most common or important action** of the screen; promotes a **constructive action** (create, add to favourites, share, start a process); **clear icon**; stays **visible while scrolling**; aligned left, centre or right; positioned **above the navigation bar** or **embedded in the bar**; rounded-square container.

**Supplementary surfaces**

- **Bottom sheet**: shows **supplementary content and actions**; can contain **menu items** (list or grid) and actions; **standard** (content completing the main content, e.g. an audio player in a music app) or **modal** (alternative to inline menus or simple dialogs on mobile; can be dragged full screen and scrolled).
- **Side sheet**: shows **secondary content anchored to one side** of the screen; lists actions on the main content (e.g. **filters**); with **predictive back** you can swipe left or right on the side sheet; **standard** or **modal** (modal is preferred on **compact windows** such as mobile; same content as standard).

**Navigation**

- **Tabs**: organise content into **different screens and views**; group content into useful **categories**; sit at the **top of the content pane, under a top app bar**; label and optional icon; **underline and colour change** for the active tab; switch by **swiping left or right**.
- **Top app bar**: **title and actions tied to the current screen**; navigation, screen titles, actions; optional **leading navigation icon** in two forms — **menu icon (hamburger)** or **back arrow**; scrolling down **hides** the bar, scrolling up **shows** it again.
- **Bottom app bar**: shows **navigation and main actions**; **up to four icon buttons plus a FAB**; do not use it in apps with a **navigation bar**, or on screens with **one or no action**; **it is not a navigation bar**; for a **destructive action**, use a **snackbar** to confirm or undo. In **Material 3 Expressive** it is **deprecated** and replaced by the **docked toolbar**.
- **Navigation bar**: **3–5 destinations of equal importance**; formerly called **bottom navigation**; icons and optional text labels; for **top-level destinations reachable from anywhere** in the app; do **not** use it for single tasks such as reading an email, preferences or settings.

**Transitions**

- **Forward and back**: platform **default behaviours** for navigation (e.g. hierarchical).
- **Lateral**: for browsing **peer content of the same set**, such as moving from one tab to another in a media library.

> [!warning] MATERIAL 3 EXPRESSIVE CHANGES
>- **Bottom app bar**: deprecated, replaced by the **docked toolbar** (lower and more flexible); a **floating toolbar** is added.
>- **Navigation bar**: the original bar is deprecated, replaced by the **flexible navigation bar** (lower).
>- **Navigation drawer**: deprecated, replaced by the **navigation rail**, compact or extended, for **medium and large windows**.
>Always check the **current documentation**.

###### THE MATERIAL DESIGN 3 COLOUR SYSTEM:

Material Design 3 **defines, assigns and customises colours** to create **coherent and accessible** interfaces. The central element is the **colour system**, which uses **algorithms** to generate coherent palettes from a **reference colour**. The system is **platform-independent**: themes can also be used to design **iOS** interfaces.

A colour theme provides: **visual coherence** (facilitates branding), **integrated accessibility** (optimised colours and contrasts), **personalisation** (adaptable to every need).

**Structure of the colour system**

- **Colour roles** (*color role*): **labels** that describe **how and where** colours are used in the interface.
- **Dynamic assignment**: every visual element is **linked to a role**, which determines the assigned colour.
- **Palette algorithm**: from the **seed colour** it generates **tones and lightness levels**.

> [!example] DEFINITION: COLOR ROLE
>A **label that associates a visual element with a specific purpose**. Examples: a button is **primary**, the background is **background**, an error message uses **error**. The role describes the **use** of the element, **not the colour** — like "colour by numbers".

**Main colour roles**

- **primary**: main interactive elements (e.g. buttons)
- **secondary**: visual accents and complements
- **tertiary**: optional colours for stylistic variations
- **background**: interface background
- **surface**: surfaces such as cards or windows
- **error**: error states or warnings
- **outline**: borders or contours of elements
- **on-** (e.g. **on-primary**, **on-background**): text and icons **on top of** the corresponding role colour
- **container** (e.g. **primary container**): **less emphasised versions** for fills

**From the algorithm to the themes**

The algorithm is defined in **Material Color Utilities (MCU)**. Input: a **seed colour**, the reference colour. Steps:

```mermaid
graph LR
    S["SEED COLOUR"] --> K["5 KEY COLOURS<br/>primary · secondary · tertiary<br/>neutral · neutral variant"]
    K --> P["PALETTE<br/>13 tone levels per key colour"]
    P --> R["COLOUR ROLES<br/>assigned by mode and context"]
    R --> C["COMPONENTS"]
```

- The algorithm works in the **HCT** colour space (**Hue, Chroma, Tone**: hue, chroma, tone).
- Each key colour gets a palette of **13 lightness levels (tones)**, from **0 (black)** to **100 (white)**.
- **Light tones** are used for backgrounds in light mode and text in dark mode; **dark tones** for text in light mode and backgrounds in dark mode.
- With accessibility rules, the algorithm assigns tones to roles. Example in the **light theme**: **primary = tone 40**, **on-primary = tone 100**; the **tone difference** between a role and its on-role ensures **contrast**.

**Dynamic colour**: from **Android 12**, the seed colour can be **extracted from the user's wallpaper** — **dynamic colour (Material You)**. The same algorithm generates key colours, palettes and roles, so the theme **adapts to the user's personalisation**. With a **brand seed**, the result is a **static theme**.

**Figma**

- **Material Theme Builder** plug-in simplifies colour theme creation.
- Themes can also be used to design **iOS** interfaces; code can be exported for **Android (XML and Jetpack Compose)** and as a **Design System Package**.
- Workflow: insert the **seed colour** → automatic **palette generation** → automatic **assignment to colour roles**.
- With the **M3 Design Kit**: create a prototype with components that **already have colour roles**; run the plug-in and create a new theme; choose the **seed** and wait for the update; enable **state layers**; select components, press **Swap**, and choose the theme (**light, dark, high contrast**).

___

###### QUICK RECALL

| Item | Answer |
|---|---|
| Seven principles | Knowledge, discoverability, action/reaction, memory, control, personalisation, consistency |
| Standard gestures | Touch, double touch, drag, swipe/fling, pinch |
| Discoverability | Do not hide controls |
| Direct manipulation | Act directly on objects; proportional reaction |
| Memory principle | Select instead of remember |
| Back types | Chronological back vs upward navigation |
| Progress bars | Determinate vs indeterminate |
| Undo | Non-blocking message; better than confirmation |
| Consistency | Same gesture same action; same function same widget |
| Material Design | Google, 2014, Android 5.0 Lollipop |
| MD versions | MD1 2014, MD2 2018, MD3 2021 (Material You) |
| Three principles | Material metaphor, bold/graphic/intentional, motion gives meaning |
| List vs card | Homogeneous vs heterogeneous content |
| Alert vs bottom sheet | System vs user; critical decision vs related actions |
| FAB | Most important constructive action |
| Navigation bar | 3–5 equal destinations, top-level |
| Tabs | Categories, under top app bar |
| Colour role | Label describing use, not colour |
| Seed colour | Reference colour generating the palette |
| Key colours | 5: primary, secondary, tertiary, neutral, neutral variant |
| Tones | 13 levels, 0 black to 100 white |
| Light theme example | primary tone 40, on-primary tone 100 |
| HCT | Hue, Chroma, Tone |
| Dynamic colour | Android 12+, seed from wallpaper (Material You) |

___

###### EXAM TRAPS

> [!warning] WATCH OUT
>- **The seven Android principles map to Nielsen's heuristics**, but they are not identical lists.
>- **Chronological back ≠ upward navigation**: the two paths can diverge.
>- **Bottom app bar is not a navigation bar**: it holds actions and up to four icon buttons + FAB.
>- **Navigation bar has 3–5 destinations of equal importance**, not single tasks.
>- **List = homogeneous, card = heterogeneous**.
>- **Alert is system-initiated and blocking; bottom sheet is user-initiated and less interrupting**.
>- **Colour roles describe use, not colour**: the same role gets different colours in light/dark or with a different seed.
>- **Material 3 uses 13 tones, not 5**: 5 are the key colours.
>- **Dynamic colour** comes from the wallpaper seed (Android 12+); a brand seed gives a **static** theme.