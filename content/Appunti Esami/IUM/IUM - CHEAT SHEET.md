___

##### IUM — CHEAT SHEET (CHAPTERS 1–13)

Revision sheet for the January multiple-choice exam. Each table row is a potential **question → answer**; **bold** marks the detail that usually discriminates between the options.

##### CH 1 — INTERFACES:

###### KEY DEFINITIONS:

| Item | Answer |
|---|---|
| Interface (dictionary) | Boundary between bodies; place where independent systems meet/communicate; means of interaction |
| Interface (HCI) | Space where human–machine interaction occurs; **hardware + software**; provides **input + output** |
| Goal of the interface | Effective operation/control from the human side + **feedback** for decision-making |
| Two actors | **Human creative**, **machine deterministic**; interaction state $I(t)$ |

###### TIMELINE:

| Year | Event | Discriminating detail |
|---|---|---|
| Antiquity | Abacus | Rules **in the human**, not in the object |
| ~1550 | Leonardo da Vinci | Machine tracing **carry-overs** |
| 1642 | Pascal, **Pascaline** | Sums/subtractions; rules wired in the **internal arrangement** |
| 1673 | Leibniz | Multiplication/division |
| 1803 | Jacquard | **Punched-card** loom |
| 1833 | Babbage | **Analytic machine**, anticipates programmable computers |
| 1842 | Ada Lovelace | **First programs** |
| 1854 | Boole | **Binary code**, Boolean algebra |
| 1889 | Hollerith | Punched cards read by **electric circuits**; 1890 census; company → **IBM** |
| 1945 | Bush, **Memex** | **Proto-hypertext**; associative trails |
| WWII | **Colossus** | Deciphering **Enigma** |
| 1946 | **ENIAC** | Ballistic trajectories; **patch cables and switches** |
| 1963 | Sutherland, **Sketchpad** | **First GUI**; CRT + pen; ancestor of CAD |
| 1965 | **PDP-8**; Olivetti **Programma 101** | Computer room → desktop; "first personal computer" in the slides |
| 1973 / 1981 | Xerox **Alto / Star** | **Desktop metaphor** |
| 1977 / 1984 | **Apple II**; **Commodore 64** | "Very first PC" / best-selling (slide labels) |
| 1984 / 1985 / 1991 | Macintosh; Windows; Linux | **WIMP** paradigm; desktop OS |
| 1997 | **Post-WIMP** (Van Dam) | **Widgetless** interfaces |

###### POST-WIMP:

| Type | Discriminating detail |
|---|---|
| **Resistive** touch | Liquids/contaminants; restaurants, factories, hospitals |
| **Capacitive** touch | Body conductor; change in the **electrostatic field/capacitance** |
| **Infrared** touch | Beams interrupted by the finger |
| **Gesture-based** | Needs tracking sensors or image processing |
| **Voice** | Speech recognition; **speaker dependent/independent** |
| **Haptic** | Specialised hardware; **force feedback** |
| **Tangible** | Physical forms = **representations and controls** |
| **Natural** | Effectively invisible; "natural" is a **UX goal**, not a property |
| **Organic** | Computers in **any shape**; ubiquitous computing |
| **Kinetic** | **Implicit**, motion-aware; incidental interaction |
| **Immersive** | VR / AR |
| **Brain** | "Ultimate frontier" |

###### NUMBERS & TRAPS:

- **Sketchpad (1963)** is the first GUI, **not** the Macintosh; **WIMP = 1984**.
- The rules of computation move **human → machine arrangement → punched holes → programs**.
- Slides call **both** the Olivetti Programma 101 (1965) and the Apple II (1977) "first personal computer": use the date/context.

##### CH 2 — NEEDFINDING:

###### DEFINITIONS:

| Item | Answer |
|---|---|
| Need | A **gap** in a system |
| Needfinding | Discovering opportunities by **recognising gaps** |
| Hawthorne effect | Behaviour changes **because it is observed** |
| Process | How things are **officially** supposed to happen |
| Practice | **Workarounds, tricks**, field experience |
| Lead user | Has **new needs first**, solves them alone; predicts future needs |
| Extreme user | **Pushes the system to the limit**; amplified needs |
| Contextual inquiry | **Observation + interview** in the natural environment |

###### METHODS:

| Method | Gives | Main risk |
|---|---|---|
| Observation | Real behaviour, **tacit knowledge** | Misinterpretation; disrupting practice |
| Diaries | Long-term, multi-location behaviour | Low motivation |
| Interviews | Depth, unexpected information | Subjective; time-consuming |
| Focus groups | Group discussion | Dominant participants |
| Surveys | Many respondents, statistics | Shallow; no follow-up |
| Contextual inquiry | Observation + interview *in situ* | "Interview mode"; bias |

###### OBSERVATION:

| Pair | Distinction |
|---|---|
| **Controlled (lab)** | Reproducible, quantitative, quick; **Hawthorne effect** |
| **Naturalistic** | "In the wild", realistic, good for ideation; hard sample/replication; no control of variables |
| **Complete observer** | "Part of the wall"; non-intrusive |
| **Complete participant** | "One of them"; like a spy; training |
| **Subjective data** | Impressions, ratings, summary, artifacts |
| **Objective data** | Anecdotes, critical incidents, observed errors/workarounds |

Five things to learn: what people do now; values/goals; larger ecology; similarities/differences; context/time.

###### INTERVIEWS:

| Good questions | Bad questions |
|---|---|
| **Open-ended**, concrete, specific | **Leading**, obvious, generic |
| In the **user's language** | Asking user to **replace the designer** |
| Known situations; **when** | **Hypothetical** scenarios |
| Follow-up; ask what "4" means | **Frequency** (humans are bad estimators); **yes/no** |
| Pilot on a trusted group | "Would you like…?"; suggesting answers |

Sequence: **introduction → warm-up → main session → cooling-off → closing** (identical introduction for every interviewee). Special interviews: **history** (event sequences), **process mapping** (whole process), **laddering** ("why? why?"), **cultural context** (unstructured), **intercepts** (one question).

###### SURVEYS & SCALES:

| Scale | Order | Distance | Zero | Meaningful statistics |
|---|---|---|---|---|
| **Nominal** | No | — | — | Counting, frequency, **mode** |
| **Ordinal** | Yes | No | — | **Median**, quartiles, rank |
| **Interval** | Yes | Yes | **Arbitrary** | **Mean**, variance |
| **Ratio** | Yes | Yes | **Fixed** | **All** |
| **Absolute** | — | — | — | Cardinality of a set |

**Likert**: level of agreement; **an even number of levels prevents the neutral response**; 4-/5-level; ranges 1–5, 1–7, 1–9.

**Contextual inquiry vs interviews**: interviews rely on **recall** and lose reasoning/mental models; CI observes **while asking**. **Vs observation**: CI is better for **in-depth thought**; direct observation is better when the activity needs no deep thought or people **cannot be interrupted** (doctors). Risks: **interview mode**, show-and-tell of frustrations, evaluator bias, biasing the user.

###### TRAPS:

- **Need ≠ solution**: "faster horse" is a solution.
- **You and the client are not representative users.**
- **Naturalistic observation is less replicable** than controlled observation.
- **Frequency questions are unreliable**: prefer log analysis.
- **Even Likert levels deliberately remove the neutral option.**

##### CH 3 — FROM NEEDS TO DESIGN:

###### DEFINITIONS:

| Item | Answer |
|---|---|
| Need | **Verb/activity**; "needs a way to…", not a noun |
| Goal | State of the application domain to achieve |
| Task | **Goal + ordered actions**; says **what**, not how; complete goal |
| Action | Task with **no problem solving** and **no control structure** |
| HTA | Task **decomposition** into sub-tasks + **plans** |
| Persona | **Semi-fictitious representation** of a user category |
| Scenario | Narrative of **one use** from one persona's viewpoint |
| Design fiction | Future world with new technology; explores ethics/context |
| Storyboard | Hand-drawn comic of a task; **no UI functionality** |

###### NEEDS, GOALS, TASKS:

- Needs **drive** goals; **multiple goals** can derive from one need; **context affects goals, not needs**; course simplification: **needs = goals**.
- Task analysis determines: **what they do** (steps), **what they use** (artifacts), **how well they succeed** (goals).
- Challenge: we design **interfaces, not tasks**; tasks and objects are **not 1:1**.
- Techniques: **task decomposition**, **knowledge-based**, **entity–relationship**, **ethnography**, **protocol analysis** (think aloud).

###### HTA:

| Element | Meaning |
|---|---|
| Hierarchy | Tasks/sub-tasks with **indentation and numbering** |
| Plan | **Order + conditions** of sub-tasks |
| Plan 0 (clean house) | 1–2–3–5 in order; if bag full, do 4 |
| Plan 3 | Any of 3.1, 3.2, 3.3 in any order |
| Stop rule | **Motor actions** are the lowest level, not always needed |
| Refining | Matched actions, restructuring, balancing complexity, generalising |

Plan constructs: **fixed sequence, optional tasks, wait for events, cycles, time-sharing, discretionary, mixtures**.

Knowledge-based analysis: objects/actions, **taxonomies**, **card sorting**, nouns/verbs; **functional** (what they do) vs **positional** (where they are) decomposition.

###### SCENARIOS & PERSONAS:

| Level | Use |
|---|---|
| **Stories** | From needfinding; what people do/want |
| **Conceptual scenarios** | Generate ideas, specify requirements; **no technology** |
| **Concrete scenarios** | Envision/evaluate; **one solution**, technology in context |
| **Use cases** | Specification/implementation → software engineering |

Persona elements: **name, photo, demographics, goals, frustrations, behaviours**. Advantages: **empathy, focus** (design for everyone → nobody), communication/consensus, decisions, measure effectiveness. Scenario: informal narrative, **no software/interface**, user's vocabulary, may reference personas; **ends when the goal is reached**.

###### STORYBOARDS:

- Shows **goal**, **task unfolding**, **satisfactory outcome**; always includes **people**; **no artistic skills** required.
- Conveys **setting, sequence, satisfaction**.
- Types: **traditional** (comic conventions), **scored** (movement/colours/sounds), **text-only** (complex behaviour).
- Hand-drawn is **quick** and **imprecise** (users focus on content, not graphics).
- **2–4 panels per task**; **2–4 storyboards for 3–5 tasks**; **do not draw screens**.

###### TRAPS:

- **Task ≠ goal ≠ action**.
- **HTA is not a UI flowchart**; plans encode order/conditions.
- **Conceptual scenarios contain no technology**.
- **Scenarios describe one use and end at the goal**.
- **Storyboards are neither prototypes nor screen designs**.

##### CH 4 — PROTOTYPING:

###### BASICS:

| Item | Answer |
|---|---|
| Prototype | Model simulating **some, not all**, aspects of a system |
| **Throw-away** | Knowledge kept, prototype discarded |
| **Incremental** | Functions added **one at a time** |
| **Evolutionary** | Each prototype is the **base for the next** |
| **Hill climbing** | Local maximum; may need to **go downhill first** |
| **Design inertia** | Never revising an initial wrong decision |

Potential problems: **time** (rapid prototyping, but no rushed evaluation), **planning/costs/contracts**, **non-functional aspects** (security, reliability, response time), **design inertia**, **symptoms vs causes**.

###### FIDELITY:

| Technique | Tests |
|---|---|
| Storyboards | **User tasks** |
| **Low-fi** | **User interactions** |
| **Med-fi** | **Visual design** |
| **Hi-fi** | **Usability details** |
| Final product | Controlled experiments |

**Wizard of Oz spans low-fi → hi-fi.**

###### PAPER PROTOTYPES:

| Item | Detail |
|---|---|
| Look & feel | **Low fidelity** |
| Depth | **High fidelity**: a human simulates the backend |
| Computer actor | Simulates the prototype; **no feedback the computer would not give** |
| Facilitator | Presents tasks; encourages **think aloud** |
| Observer | **Keeps mouth shut**, takes notes |
| Can learn | Conceptual model, functionality, navigation/flow, terminology, screen contents |
| Cannot learn | **Look** (colour/font/whitespace), **feel/efficiency**, **response time**, small changes (all visible), exploration vs deliberation |

**Myths**: "I can't draw" → irrelevant; **wireframe tools (Balsamiq) → no** (focus on margins/alignments); other tools look too real and are evolutionary; blackboard → no (can't test); users behave the same → research says low-fi is fine; "not professional" → professionalism is **involving users early**; "can't prototype interactivity" → most UIs are **point & click**.

###### MEDIUM & HIGH FIDELITY:

| | Medium | High |
|---|---|---|
| Also called | **Mock-up / wireframe** | Final-looking prototype |
| Look | **Wavy/imprecise**, grayscale, static | Final layout, colours, graphics |
| Interaction | **Click, not interact**; static paths; "hunt for the hotspot" | Realistic widgets; semi-interactive |
| Tools | **Figma, Balsamiq, Moqups** | **InVision, Figma, Webflow, Principle, Froont** |
| Learn | UI understanding + workflow | Layout, colours/fonts, feedback, efficiency |
| Cost | Low | **High**; more graphic than interaction design |

###### WIZARD OF OZ:

- **Human in the loop** simulates machine behaviour: the **"man behind the curtain"**.
- Fakes technology or fills missing functionality; often future tech (speech, learning).
- Wizard may be hidden or visible, but **must always be revealed at the end**.
- Implementation: tasks/scenarios → UI mock-ups + **hooks** → **back-office** → **rules of behaviour**.
- Benefits: fast/cheap, more real than paper, easy variations, finds bugs, envisions hard-to-build apps, designers learn the algorithm.
- Risks: **over-optimistic**, **difficult wizard behaviour/timing**, **at least two researchers**.

###### TRAPS:

- **Low fidelity ≠ low usefulness**: paper is low look & feel but **high depth**.
- Paper **cannot test colours, fonts, response time, efficiency**.
- **Medium is static; high is interactive and looks final.**
- **WoZ is not paper**: real UI + **human simulating the algorithms**.

##### CH 5 — EVALUATION I:

###### BASICS:

| Item | Answer |
|---|---|
| Evaluation (Dix) | Needs an **artifact**; tests **usability + functionality**; lab/field/users; design + implementation; **all stages** |
| Goals | Extent of functionality; effect on user; **identify problems** |
| Participants | **Representative, homogeneous, knowledgeable** |
| Nielsen | At least **3–5 users** |
| Test script | Potential real situation; users, actions, tools, contexts; free use possible (not in project) |

| | Lab | Field |
|---|---|---|
| **Pros** | Equipment; uninterrupted environment | Natural context; longitudinal studies |
| **Cons** | **Lack of context**; hard to observe cooperation | **Distractions; noise** |
| **When** | Dangerous/impractical location | Context crucial or longitudinal |

###### OBSERVATIONAL METHODS:

| Method | Key |
|---|---|
| **Think Aloud** | User describes what/why while performing; **simple, insightful, shows actual use**; **subjective, selective, alters performance** |
| **Cooperative evaluation** | Variation of TA; user **collaborates**; **both can ask**; less constrained, encourages criticism, clarification |
| **Protocol analysis** | **Recording** of the session; media trade-offs; mixed use; transcription hard |
| **Post-task walkthrough** | Transcript **played back**; **immediate** (fresh) vs **delayed** (time to prepare); reasons/alternatives; when TA impossible |

Protocol media: **paper/pencil** cheap but limited; **audio** good for TA, hard to match; **video** accurate but **obtrusive**; **computer logging** unobtrusive but **big data**; **user notebooks** coarse/subjective, good for longitudinal.

Subjectivity: depends on evaluator skills; **evaluator bias** reduced by **multiple evaluators**; user response also subjective; these methods give **qualitative** (non-numeric) data. Ethics: **anonymous IDs, aggregated data, rewards**.

###### TRAPS:

- **Think Aloud alters performance** (a limitation).
- **Cooperative = user can ask questions**.
- **Post-task walkthrough is after the task**, not during.
- **Video → obtrusive; logging → too much data.**
- **Subjective methods → qualitative data.**

##### CH 6 — EXPERIMENTS AND A/B TESTING:

###### EXPERIMENT:

| Item | Answer |
|---|---|
| Experimental evaluation | **Controlled** assessment of specific interactive behaviour |
| Ingredients | Participants, variables, hypothesis, design |
| **IV** | What is **changed** to create conditions |
| **DV** | What is **measured** |
| **H1** | The IV **causes** a difference in the DV |
| **H0** | **No difference**; the goal is to refute it |
| **Control** | Baseline, **no modification** |
| **Experimental** | Control + **one IV** changed; control guarantees causality |

| | Between subjects | Within subjects |
|---|---|---|
| Participants | **One condition each**, test once | **All conditions**, test 2+ times |
| Pros | **No learning transfer** | Fewer participants; user differences matter less |
| Cons | More participants; user differences | **Learning transfer** |

**Counterbalancing**: half in one order, half in the reverse; **distributes** the order effect, **does not eliminate it**.

###### ANALYSIS:

| Data | Between | Within |
|---|---|---|
| **Normal** | Independent **t-test** | Paired **t-test** |
| **Non-normal** | **Mann–Whitney** | **Wilcoxon** |
| **Categorical** | **Chi-square** / contingency tables | **Chi-square** |

- **p-value**: probability of such extreme data **if H0 true**.
- **α**: threshold fixed **before** (0.05 or 0.01).
- **p < α** → reject H0; **p ≥ α** → cannot reject, but **does not prove H0**.
- **Type I**: false positive, probability **α**. **Type II**: false negative. **Power = 1 − β**, grows with sample size.

###### A/B TESTING:

- **One IV, two values (A/B)**, two conditions (A control, B variant), **random assignment**, usually online.
- H0: no difference; H1: significant difference; reject if **p < 0.05**; **t-test** for means; **z-test/chi-square** for conversion rates.
- HubSpot: A/B/C variants; **CVR = sign-ups**; secondary **CTA clicks + engagement**; B **+6%** CVR vs A.
- Pros: simple, measurable, clear. Cons: **only two conditions**, hard to choose what to measure, small differences need **many users**.

###### TRAPS:

- **The control condition guarantees causality**.
- **Between = different people; within = same people.**
- **p ≥ α does not prove H0.**
- **Type I = α; type II = β; power = 1 − β.**
- **A/B compares exactly two conditions.**

##### CH 7 — EXPERT-BASED EVALUATION:

###### BASICS:

| Item | Answer |
|---|---|
| Why experts | Evaluate often; later errors **cost more**; users in every evaluation are **expensive** |
| What they judge | Impact on the **"typical user"** |
| Advantages | **Cheap**; all phases |
| Limitation | **No real use**; only adherence to known principles |
| Methods | **Cognitive walkthrough, heuristic evaluation, model-based, review-based** |

###### COGNITIVE WALKTHROUGH:

- **Polson et al., 1992**; evaluates **ease of learning**; performed by a **cognitive psychology expert**.
- Inputs: **system specs, task, typical user, step sequence**.
- Three questions per step: **know the action? see the action? interpret the feedback?**
- Output: **problems + severity** on a form.
- Zoom: hidden up-arrow, vague "Advanced Sharing Options", default "Only Host" not communicated.

###### HEURISTIC EVALUATION:

- **Heuristic** = guideline / general principle / practical rule.
- **Nielsen & Molich (1994)**, **10 heuristics**; evaluator finds **violations + severity**.
- The 10: **visibility; match with real world; user control; consistency; error prevention; recognition; flexibility; minimalism; error recovery; help/documentation**.

###### MODEL-BASED & REVIEW-BASED:

| Model | Use |
|---|---|
| **Fitts** | $T = k \log_2(D/S + 1.0)$; $k \approx 200$ ms/bit; larger/closer = faster |
| **GOMS** | Goals, Operators, Methods, Selections; predicts performance |
| **KLM** | Keystroke-Level Model; **low-level physical tasks** |
| **Dialog models** | Sequences, **unreachable states**, circular dialogues |
| **Review-based** | Previous studies; **transferability**; expert checks assumptions |

###### TRAPS:

- **CW = learning**, not expert performance/aesthetics.
- **Heuristic evaluation is not a user test.**
- **Fitts = movement time; KLM = low-level task time; GOMS = performance.**
- **Review-based needs transferability + expert.**

##### CH 8 — WATERFALL, AGILE, AGILE UCD:

###### WATERFALL:

- Sequence: **requirements specification → architectural design → detailed design → coding/unit testing → integration/testing → operation/maintenance**.
- Activities: requirements (what the system must offer), architecture (high-level components/relations), detailed design (modules, guided by **non-functional requirements**).
- **Linearity is impossible**: lots of **feedback** back to earlier phases.
- Civil engineering vs software: construction is **90% vs 10%** and easy to predict; in software construction is almost free, **all effort is design**, so **predictability is impossible**.

###### WHY IT FAILS:

Specifications change during development because: **context changes; problem better understood; unexpected uses; new business requirements; technology advances; new ideas**. Iterative design + prototypes (throw-away/incremental/evolutionary) overcome incomplete requirements.

###### AGILE:

- Favours **frequent inspection, adaptation, teamwork/self-organisation, rapid release, alignment with the client**.
- **Adaptive, not predictive** (welcomes change).
- **People-oriented, not process-oriented** (process supports the team).

###### AGILE UCD:

- **Waterfall = bad**: assumes you know what you are doing at the start.
- Designers **oscillate** problem ↔ solution: **gather data → analyse → formulate solution → implement**.
- **Washing machine = good**: **iterative, early + rapid release, multidisciplinary**.
- Agile practices: **sprints, user stories, pair design/programming, close-proximity teams, early rapid release, multidisciplinary**.
- UCD practices: **UCD, iterations, personas, scenarios, contextual research, user testing**.
- Weak points of Agile alone: **early release, end-user involvement, multidisciplinary collaboration**.
- **Cycle Zero**: product goals, shared vision, contextual research, personas + scenarios.
- **Two loops**: **user-research/design** and **design/development**, running **concurrently**.
- Principles: involvement/communication/multidisciplinary; specialisation; **no fine-grained estimates**; **fix time slots, adapt objectives**; **design and develop concurrently**; **change always possible**; **release early and often**.

###### TRAPS:

- **Waterfall fails for interactive systems**, not "always".
- **Agile is adaptive + people-oriented.**
- **Cycle Zero is not the first sprint.**
- **Two loops are concurrent.**
- **Fix time, adapt objectives.**

##### CH 9 — MODES, AFFORDANCES, SIGNIFIERS:

###### TERMINOLOGY:

| Term | Meaning |
|---|---|
| Content | Information with meaning/usefulness for the user |
| GID | **Graphical Input Device** |
| Tap | Press and release |
| Click | Position GID + tap GID button |
| Double-click | Two clicks **without moving** |
| Drag/swipe | Press, move, release elsewhere |
| Gesture | Sequence completed **automatically** once started |

###### MODES:

- **Mode** = state in which the **same gesture has a different interpretation**.
- **Mode error** = user misclassifies the situation (Norman, 1981).
- Examples: flashlight, alarm clock, **Caps Lock**.
- **Experience does not protect** (habits); inexperience does not either.
- Minimise: **avoid modes; make them distinguishable; make wrong-mode commands ineffective** (Norman, 1983).
- **Temporary mode**: vanishes after use (Word brush). **Quasi-mode**: held physically (**Shift, Ctrl**).

###### MODE vs MODAL:

- **Modal (Raskin)**: state **not in the locus of attention** + **N > 1 possible responses**.
- **Non-modal** only if not modal for **any** gesture; measure = probability of a non-modal gesture (**0 fully modal, 1 fully non-modal**).
- **Backspace**: normally non-modal; **modal with an active selection**.
- **Mode vs modal**: mode = state; modal = property **relative to a gesture**, presupposes a mode.
- Mobile: alerts/dialogs/new-message sheet = **modal**; bottom sheets, PiP, mini player, quick reply = **modeless**.
- Criterion: **does the background gesture still produce the same response?**

###### NOUN-VERB vs VERB-NOUN:

| | **Noun-verb** (object-action) | **Verb-noun** (action-object) |
|---|---|---|
| Order | **Object → action** | **Action → object** |
| Attention shifts | **One** | **Two** |
| Interruption | Reversible, no extra action | **Mode error** risk |
| Mobile example | Long-press → menu; **swipe actions** | Fixed "Edit" button → select |
| Prefer when | **Frequent, quick actions** | **Complex tasks** |

**Feedback**: simple success → **animation**; destructive → **non-blocking Undo** (a confirmation is itself a mode); negative outcome → **explicit feedback**.

###### AFFORDANCE & SIGNIFIER:

| | **Affordance** | **Signifier** |
|---|---|---|
| What | Relation object ↔ agent: **possible actions** | **Perceptible cue** communicating the action |
| Question | What can be done? | How does the user find out? |
| Door | Handle allows pulling | "PULL" plate |
| Without the other | **Hidden affordance** (possible, invisible) | **False affordance** (cue, impossible) |
| Can it be wrong? | No | Yes |

**Gibson**: affordance is an **environmental property**, exists **independently of perception**. **Norman (1990)**: focuses on **what the user perceives**. **Norman (2008)**: separates **affordances = possible actions**, **signifiers = cues**. On a **flat screen** every element has the same affordance (**touch**), so **signifiers** do the work.

Four cases: **perceived affordance** (cue + real action), **hidden affordance** (real action, no cue), **false affordance** (cue, no action), **neither**.

###### TRAPS:

- **Mode ≠ modal.**
- **Modal requires N > 1 and state outside attention.**
- **Backspace is the classic non-modal exception** (selection).
- **Noun-verb = one shift, no mode.**
- **Affordance ≠ signifier.**
- **Hidden vs false affordance.**

##### CH 10 — MOBILE DESIGN:

###### CONSTRAINTS → CONSEQUENCES:

| Constraint | Design consequence |
|---|---|
| Moving, in a hurry, interrupted | **Short, resumable tasks** |
| Divided attention, variable environment | Few steps, clear feedback, **good contrast**, not audio only |
| Small screen (5–7") | **One main function per screen** |
| Touch input | **Large, spaced targets**; main controls at the bottom |
| Limited memory/battery/network | Load little, **save locally**, show connection state |
| App interrupted/killed | **Save state**, resume where the user was |
| Minimal help | **Standard controls**, logical screens, clear back |

**Numbers**: **44×44 pt (Apple)**, **48×48 dp (Google)**; **5–7 inches**; **situational impairments** = limitations due to the situation, **not the user**.

**Touch**: no hover; finger covers; on-screen keyboard; thumb zones. **Sensors/permissions**: ask **when needed**, explain why; notifications few/useful/controllable; privacy. **One screen at a time**: no windows; tablet/foldable split screen; porting → **sequential screens** or only some sub-tasks.

**Lifecycle**: **foreground → background (suspended) → terminated** by the system; return → **saved state**. Avoid forcing **settings outside the app**.

**Guidelines**: **Apple HIG**, **Google Material Design**; **back differs**: Android **system back**, iOS **bar button or left-edge gesture**; adapt content, don't copy desktop; check current versions. **Accessibility**: resizable text, contrast, not colour alone, **VoiceOver/TalkBack** labels, large targets, alternative gestures.

###### TRAPS:

- **Situational impairments are temporary**, not disabilities.
- **44×44 = Apple; 48×48 = Google.**
- **Pixel density ≠ readability**: size + contrast.
- **Background apps can be killed**, not just paused.
- **Android system back vs iOS bar/edge back.**

##### CH 11 — APP STYLES AND PRODUCTIVITY APPS:

###### THREE STYLES:

| | **Productivity** | **Utility** | **Immersive** |
|---|---|---|---|
| Goal | Task on **detailed data** | **Essential information** | **Experience** |
| Info | Detailed, little per screen | A lot, shallow | Rich, context-specific |
| Interaction | **A lot** | **Little** | **Continuous** |
| Navigation | **Hierarchical**, one screen per level | **Flat** lists/preferences | Full-screen environment |
| Controls | **Standard** | **Standard** | **Own** |
| Example | Mail | Weather | Game, AR |

**Productivity**: task-focused; **one view per level**; master–detail, tabs, back; **search, undo, autosave**; preferences reduce repetitive choices. Mail: **account → folders → message list → message**.

**Utility**: little input; **no/little hierarchy**; lists **not linked hierarchically**; preferences **inside the app** (avoid system-settings interruption); today **widgets, notifications, watch complications** = utility in miniature; **design the essential view first**.

**Immersive**: **own controls**; discovering them is part of the experience. Benefits: coherent experience, involvement, identity. Costs: **learning/onboarding**, **accessibility**, **inconsistency** with the platform.

###### PRODUCTIVITY APPS & MODES:

- Structure: **list of objects → n-ary hierarchy → tasks on objects**.
- Gmail: tap conversation → child view; **swipe** to archive; **pencil** to compose; detail view actions in top bar = **noun-verb**.
- **Hierarchical view**: enters **from the right**, back returns to **parent**, **no mode**.
- **Modal view**: enters **from the bottom**, **no hierarchy**, **creates a mode**; used to **add an object**.
- **Navigate/archive = noun-verb, no mode**; **add = verb-noun, modal, mode**.
- **Compose**: verb-noun, modal rises from bottom; success = **new element animation**, failure = **explicit feedback**.
- **View stack**: last in, first out; iOS convention; Android system back.
- Default view = **root**; on return from background **restore the last view**.

###### TRAPS:

- **Productivity = detailed data; utility = essential info.**
- **Utility lists are not hierarchical.**
- **Immersive controls are non-standard by design** (cost + benefit).
- **Hierarchical = right-to-left; modal = bottom-up.**
- **Add object = verb-noun/modal; act on object = noun-verb/modeless.**
- **A confirmation is a mode; Undo is better.**

##### CH 12 — DESIGN PATTERNS AND DARK PATTERNS:

###### DESIGN PATTERNS:

- **Christopher Alexander** (architecture): a pattern describes a **recurring problem** and the **core of its solution**, usable "**a million times over, without ever doing it the same way twice**".
- **Not too general, not too specific**; a **shared language**; **readable by non-experts**.
- Web: **accordion, dropdown, cards, breadcrumbs, hamburger**.
- Mobile/Android: **toolbar, app bar, tabs, navigation drawer, scrolling/paging**.

###### DARK PATTERNS:

- **Deceptive designs** against the user's interest; term coined by **Harry Brignull, 2010**; gallery **deceptive.design**.
- Alternative name: **deceptive designs**; "dark" is criticised for the **"bad is black" effect**.
- **Attention economy**: attention = currency; we pay with **time**; attention/data sold to advertisers; **Alphabet ~$1T, Meta ~$700B**.
- **ACDP** (Attention-Capture Damaging Pattern): exploits **psychological vulnerabilities** to capture attention; user loses **goals, time, control**, then feels **regret**; goal = **continuous usage, daily visits, interactions**.
- Strategies: automate decisions; exploit **variable reward**, **immediate gratification**, **cognitive biases**; context affects perception (**Checkershadow illusion**).
- Techniques: notifications mimic **danger**; likes/comments → **variable reward + dopamine + social comparison**; mix old/new content = **slot machines**.
- Impacts: **digital addiction, lost attention/productivity, loss of agency, regret**.

| Example | Mechanism |
|---|---|
| **Guilty-pleasure recommendations** | Content-based / collaborative filtering; **value-alignment problem**; variable reward |
| **Neverending autoplay** | No stopping point; option hidden; prolongs sessions; reduces autonomy |
| **Casino pull-to-refresh** | Animated reload; compulsive; **slot-machine** effect |
| **Infinite scrolling** | Automatic loading; less effort; **endless sessions** |

###### TRAPS:

- **A pattern is not a fixed template.**
- **Dark patterns are deliberate.**
- **"Deceptive designs" is the alternative term.**
- **Variable reward** links autoplay, pull-to-refresh, infinite scroll.
- **Recommendations are not inherently dark**: only when goals **misalign**.

##### CH 13 — ANDROID AND MATERIAL DESIGN:

###### SEVEN PRINCIPLES:

| Principle | Key |
|---|---|
| **1. Exploit user knowledge** | Standard widgets, gestures, metaphors |
| **2. Discoverability** | **Do not hide controls**; rare actions in overflow |
| **3. Action and reaction** | **Direct manipulation + feedback** (proportionate) |
| **4. Memory** | **Select instead of remember** |
| **5. User in control** | Where am I, **back**, cancel, progress, **undo** |
| **6. Personalisation** | Learn preferences, suggest, defaults, customisation |
| **7. Consistency** | Same gesture/action, avoid modes, same widget, themes |

**Back**: **chronological back** (reverse visit order) vs **upward navigation** (hierarchy); they **do not always coincide**. **Progress**: **determinate** vs **indeterminate**. **Undo** = non-blocking message; **no mode**.

**Mapping to Nielsen**: knowledge → consistency/match; discoverability → visibility/recognition; action/reaction → visibility of status; memory → recognition; control → user freedom; personalisation → flexibility; consistency → consistency/error prevention.

###### MATERIAL DESIGN:

- Google design system; **2014 Android 5.0 Lollipop**; **MD2 2018**; **MD3 2021 Material You**.
- Three principles: **material metaphor** (paper surfaces/shadows); **bold, graphic, intentional**; **motion provides meaning**.
- **Elevation/shadow** = hierarchy/importance.
- **List vs card**: homogeneous/dense (inbox) vs heterogeneous/rich (trips).
- **Alert vs bottom sheet**: **system** vs **user**; **blocking/critical** vs **less interrupting/related actions**.
- **FAB**: most important **constructive** action; visible while scrolling.
- **Navigation bar**: **3–5 equal destinations**, top-level; **not** for single tasks.
- **Top app bar**: title/actions; hamburger or back; hides on scroll down.
- **Bottom app bar**: actions + up to **4 icon buttons + FAB**; **not** a navigation bar; deprecated in M3 Expressive → **docked toolbar**.
- **Tabs**: categories under top app bar; swipe left/right.
- **Transitions**: **forward/back** (hierarchical) vs **lateral** (peer content).

###### COLOUR SYSTEM (MD3):

- **Color role** = **label for use**, not colour (primary button, background, error).
- Roles: **primary, secondary, tertiary, background, surface, error, outline, on-*, container**.
- Algorithm **MCU**: **seed colour → 5 key colours** (primary, secondary, tertiary, neutral, neutral variant) → **13 tones** (0 black–100 white) → **roles** → components.
- Works in **HCT** (Hue, Chroma, Tone).
- Light theme example: **primary = tone 40**, **on-primary = tone 100**; tone difference = **contrast**.
- **Dynamic colour**: Android 12+, seed from **wallpaper** (Material You); brand seed → **static** theme.
- **Figma**: Material Theme Builder; seed → palette → roles; export XML/Jetpack Compose/Design System Package; M3 Design Kit → **Swap** theme.

###### TRAPS:

- **Seven principles ≈ Nielsen, but not identical.**
- **Chronological back ≠ upward navigation.**
- **Bottom app bar ≠ navigation bar.**
- **Navigation bar = 3–5 equal destinations.**
- **List = homogeneous; card = heterogeneous.**
- **Alert = system/blocking; bottom sheet = user/less interrupting.**
- **Colour roles describe use, not colour.**
- **5 key colours, 13 tones** (not 5 tones).
- **Dynamic colour = wallpaper seed; brand seed = static.**

##### FORMULAS AND NUMBERS:

| Item | Value |
|---|---|
| Fitts's law | $T = k \log_2\left(\frac{D}{S} + 1.0\right)$, $k \approx 200$ ms/bit |
| Significance | α = **0.05** or **0.01** |
| Power | $1-\beta$ |
| Evaluation users | **3–5** (Nielsen) |
| Heuristics | **10** (Nielsen & Molich, 1994) |
| Touch targets | **44×44 pt** Apple; **48×48 dp** Google |
| Smartphone screen | **5–7 inches** |
| Storyboard | **2–4 panels** per task; **2–4 storyboards** for **3–5 tasks** |
| Navigation bar | **3–5 destinations** |
| Bottom app bar | up to **4 icon buttons + FAB** |
| MD3 key colours | **5** |
| MD3 tones | **13** (0–100) |
| Light theme | primary **40**, on-primary **100** |
| MD versions | 2014, 2018, 2021 |

##### GLOSSARY IT ↔ EN:

| Italiano | English |
|---|---|
| Interfaccia | Interface |
| Bisogni / necessità | Needs |
| Analisi dei bisogni | Needfinding |
| Osservazione | Observation |
| Diario | Diary |
| Intervista | Interview |
| Questionario | Questionnaire / survey |
| Analisi dei compiti | Task analysis |
| Gerarchia dei compiti | Hierarchical task analysis (HTA) |
| Personas | Personas |
| Scenari | Scenarios |
| Storyboard | Storyboard |
| Prototipo a bassa fedeltà | Low-fidelity prototype |
| Mago di Oz | Wizard of Oz |
| Valutazione euristica | Heuristic evaluation |
| Percorso cognitivo | Cognitive walkthrough |
| Esperimento | Experiment |
| Variabile indipendente / dipendente | Independent / dependent variable |
| Ipotesi nulla / alternativa | Null / alternative hypothesis |
| Errore di tipo I / II | Type I / II error |
| Test A/B | A/B testing |
| Modello a cascata | Waterfall model |
| Metodi agili | Agile methods |
| Modo | Mode |
| Modale | Modal |
| Affordance | Affordance |
| Significante | Signifier |
| Applicazione di produttività | Productivity application |
| Applicazione utilità | Utility application |
| Applicazione immersiva | Immersive application |
| Vista gerarchica / modale | Hierarchical / modal view |
| Pattern di progettazione | Design pattern |
| Pattern oscuro | Dark pattern |
| Economia dell'attenzione | Attention economy |
| Ruolo di colore | Color role |
| Colore seed | Seed colour |

___

###### TOP TRAPS — LAST-MINUTE CHECK

> [!warning] THE 15 MOST LIKELY DISTRACTORS
>- **Sketchpad (1963)** = first GUI; **WIMP (1984)**.
>- **Memex** = proto-hypertext, **not** a computer.
>- **Need ≠ solution**; "faster horse" is a solution.
>- **You/client are not representative users.**
>- **Naturalistic observation** is realistic but **less replicable**; **controlled** has the **Hawthorne effect**.
>- **Even Likert levels** remove the neutral option.
>- **Task ≠ goal ≠ action**; **HTA plans** encode order/conditions.
>- **Paper prototype**: low look & feel, **high depth**; cannot test colours/response time.
>- **Wizard of Oz** must be **revealed at the end**; ≥ 2 researchers.
>- **Think Aloud** alters performance; **cooperative** lets the user ask questions.
>- **Between = different people; within = same people**; **counterbalancing does not eliminate** order effects.
>- **p ≥ α does not prove H0**; **power = 1 − β**.
>- **Waterfall fails for interactive systems** because specifications change; **Cycle Zero ≠ first sprint**.
>- **Mode ≠ modal**; **noun-verb = one attention shift, no mode**.
>- **44×44 pt Apple, 48×48 dp Google**; **bottom app bar ≠ navigation bar**.