___

##### IUM — CHAPTER 10: DESIGNING MOBILE APPLICATIONS

Mobile use is **intermittent, interruptible and attention-poor**. Every constraint of the device and of the situation becomes a **design consequence**.

###### THE MOBILE CONTEXT:

The user of a mobile device:

- is **moving**, and does not concentrate for long;
- performs tasks **in the gaps of time**, with little time available and often **in a hurry**;
- is **frequently interrupted** by external events, **asynchronously**;
- sometimes needs **not to disturb others** (cinema, theatre).

> [!info] CONSEQUENCE
>Design **short tasks that can be interrupted and resumed**.

###### DIVIDED ATTENTION AND SITUATIONAL IMPAIRMENTS:

- Possible **simultaneous attention demands** from other activities (e.g. driving).
- **Sight, hearing and hands** may be busy.
- **Poor or variable lighting**, noise.

> [!example] DEFINITION: SITUATIONAL IMPAIRMENTS
>**Limitations due to the situation, not to the user.** They are temporary and contextual, and must be designed for.

Consequence: **few steps, clearly visible feedback, good contrast, and never audio only**.

###### THE SMARTPHONE SCREEN:

- **Small size**: 5–7 inches.
- **High pixel density**: readability depends on **text size and contrast**, not on resolution.
- **Crowding**: there is no space for elements that are not strictly necessary.

Consequence: **one main function per screen**, text readable **without zoom**.

###### TOUCH INPUT:

- The finger is **imprecise and covers what it touches**: there is **no hover**.
- **Large targets**: about **44×44 pt (Apple)** and **48×48 dp (Google)**.
- **Gestures instead of clicks and right-clicks**: they must be made **discoverable**.
- The **on-screen keyboard covers part of the interface**.
- **One-handed use**: thumb-reachable zones matter.

Consequence: **large, spaced targets**, main controls **at the bottom**.

###### LIMITED RESOURCES: MEMORY, BATTERY AND NETWORK:

- **Memory**: remove memory leaks, reduce file sizes (images and other formats) to what is necessary.
- **Battery**: screen, network and GPS consume energy; avoid useless background work.
- **Network**: intermittent and with variable latency; the app must work even with a **weak or absent** connection.

Consequence: **load little, save locally, show the connection state**.

###### SENSORS, PERMISSIONS AND NOTIFICATIONS:

- The device **knows the context**: position, movement, camera, microphone.
- **Permissions** must be requested **when they are needed**, explaining why.
- **Notifications interrupt** the user: few, useful and controllable.

Consequence: use context to **reduce the user's work**, without **invading privacy**.

###### ONE SCREEN AT A TIME:

- On a phone there are **no windows**: the user reaches screens **sequentially**.
- Tablets and foldables allow **split screen** and multiple windows, but the **phone remains the reference case**.
- Porting applications that need multiple windows on desktop/browser: **reorganise them into sequential screens**, or **port only some sub-tasks**.

###### INTERRUPTIONS AND THE APP LIFECYCLE:

An app is never alone: it can be **interrupted** (phone call, notification, app switch) and go to the **background**. In the background the system may **suspend or terminate** it to free memory. Therefore the app **must not lose data and state**, and must **restart quickly from where it was**. Settings **outside the app** interrupt use: avoid forcing the user to change them.

```mermaid
graph LR
    F["FOREGROUND<br/>user is using the app"] -->|"call · notification · app switch"| B["BACKGROUND<br/>(suspended)"]
    B -->|"low memory"| T["TERMINATED<br/>by the system"]
    B -->|"user returns"| F
    T -->|"state restored"| F
```

###### DESIGN GUIDELINES:

- **Minimal help**: mobile users have no time, will or way to read help; help must not take screen space; use **standard controls** the user already knows; design **logical, comprehensible sequences** of screens; give every screen a **clear way back** (back button, system gesture).
- **Platform guidelines**: **Apple Human Interface Guidelines**, **Google Material Design**. Following them makes the app **familiar**. **Back differs**: on Android there is the **system back**; on iOS the **bar button** or the **left-edge gesture**. Adapt the **content** to the platform, do not copy the desktop interface. Guidelines **change with every version**: always check the current ones.
- **Accessibility**: text **resizable** by the user; sufficient **contrast**; never rely on **colour alone**; **labels for screen readers** (VoiceOver, TalkBack) on buttons and images; **large targets and alternative gestures**. The same choices help people using the phone **one-handed, while moving, or in sunlight**.

> [!info] FROM CONSTRAINT TO DESIGN CONSEQUENCE
>| Constraint | Design consequence |
>|---|---|
>| Little time, frequent interruptions | Short, resumable tasks |
>| Divided attention, variable environment | Few steps, clear feedback, good contrast |
>| Small screen | One main function per screen |
>| Touch input | Large targets, thumb-reachable controls |
>| Limited battery, memory, network | Little data, offline use, little background work |
>| App interrupted or killed | Save state and resume where the user was |
>| Minimal help | Standard controls and platform guidelines |

___

###### QUICK RECALL

| Item | Answer |
|---|---|
| Mobile user | Moving, in a hurry, interrupted asynchronously |
| Situational impairment | Limitation due to the situation, not the user |
| Smartphone screen | 5–7 inches; readability = size + contrast |
| Touch target Apple | 44×44 pt |
| Touch target Google | 48×48 dp |
| Touch input | No hover; finger covers the target |
| Limited resources | Memory, battery, intermittent network |
| Permissions | Ask when needed, explain why |
| Notifications | Few, useful, controllable |
| Phone navigation | Sequential screens, no windows |
| Lifecycle | Foreground → background → terminated |
| Minimal help | Standard controls, logical screens, clear back |
| Platform guidelines | Apple HIG, Google Material Design |
| Android back | System back button/gesture |
| iOS back | Bar button or left-edge gesture |
| Accessibility | Resizable text, contrast, labels, large targets |

___

###### EXAM TRAPS

> [!warning] WATCH OUT
>- **Situational impairments are temporary and situational**, not user disabilities.
>- **44×44 pt is Apple**, **48×48 dp is Google**: do not swap them.
>- **High pixel density does not guarantee readability**: size and contrast do.
>- **The phone has no windows**: porting a desktop app means **reorganising it into sequential screens**.
>- **Background apps can be killed**: state must be saved, not only paused.
>- **Platform guidelines differ on back**: Android system back vs iOS bar button/left-edge gesture.