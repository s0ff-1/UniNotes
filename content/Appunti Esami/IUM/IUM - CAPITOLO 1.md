___

##### IUM — CHAPTER 1: INTERFACES

*Interazione Uomo Macchina* (Human–Computer Interaction) studies how people and machines communicate. This chapter introduces the object at the centre of that communication — the **interface** — and traces its evolution from mechanical calculators to post-WIMP interaction.

###### WHAT AN INTERFACE IS:

The slides begin with the dictionary (Merriam-Webster), which offers three senses of the word: a physical boundary between two bodies or phases; the place where independent systems meet, act and communicate; and the means by which that communication is achieved. HCI then generalises the notion to hardware and software.

> [!example] DEFINITION: INTERFACE (DICTIONARY)
>1. A surface forming a common boundary of two bodies, spaces, or phases (e.g. an oil–water interface).
>2. a. The place at which independent and often unrelated systems meet and act on or communicate with each other (e.g. the man–machine interface).
>3. b. The means by which interaction or communication is achieved at an interface.

> [!example] DEFINITION: USER INTERFACE (HCI)
>The user interface is the **space where interaction between humans and machines occurs**. Its goal is to allow **effective operation and control of the machine from the human end**, while the machine simultaneously **feeds back information** that aids the operator's decision-making process. It includes **hardware** (physical) and **software** (logical) elements.

Every interface provides two directions:

- **input** — allows users to manipulate a system;
- **output** — allows the system to indicate the effects of the user's manipulation.

###### TWO ACTORS, ONE CHANNEL:

An interface is not a one-way door: it puts two actors with opposite natures in contact.

```mermaid
graph LR
    H["HUMAN<br/>creative"] -->|"input · interpretation"| I["INTERFACE<br/>I(t)"]
    I -->|"output"| M["MACHINE<br/>deterministic"]
    M -->|"feedback"| I
    I -->|"interpretation"| H
```

The human is **creative**, the machine is **deterministic**, and the interaction state $I(t)$ evolves over time. Both sides *interpret*: the human interprets the machine's output, the machine executes an interpretation of the human's input.

> [!info] KEY IDEA
>The interface is both a **boundary** and a **translator**. Design is the art of making that translation predictable, efficient and pleasant.

###### "WHERE ARE THE COMPUTING RULES?":

The historical part of the lecture asks the same question at every step: **where do the rules of computation live** — in the user, in the physical arrangement of the machine, or in a program? The answer moves progressively *into* the machine and then *into software*.

**From tools to machines**

- **Abacus** — used by Greeks, pre-Columbian civilisations and Chinese. Interface: fingers on the computing elements (input), arrangement of the elements (output). The computing rules are *not in the object*: they stay in the human.
- **Around 1550 — Leonardo da Vinci** designs a machine able to **trace carry-overs**.
- **1642 — Blaise Pascal** builds the **Pascaline**: sums and subtractions. Input: levers. Output: arrangement of external elements. The rules are **"wired" in the arrangement of internal elements**.
- **1673 — Gottfried Leibniz** builds a machine for **multiplications and divisions**.

**The punched-card line**

- **1803 — Joseph Marie Jacquard** presents a device for textile production: a structure mounted over a weaving loom, with a **ribbon of punched cardboards** and a drive chain that makes the punched frames step forward. A prototype seems to have existed in the second half of the 15th century, built by a weaver from Catanzaro known in Lyon as *Jean le Calabrais*.
- **1833 — Charles Babbage** invents the **analytic machine**, which anticipates programmable computers.
- **1842 — Ada Byron, countess of Lovelace** (1815–1852), daughter of Lord Byron and Annabella Milbanke, writes the **first programs in history** using Babbage's machine.
- **1854 — George Boole** (1815–1864), an Irish primary-school teacher, invents the **binary code**; **Boolean algebra** is born. Most logics, once insignificant details are removed, can be conceived as a series of **binary choices**.
- **1889 — Hermann Hollerith** (1860–1929) patents the use of **punched cards read through the analysis of electric circuits**, closed in correspondence with the card holes. Used for the **American census of 1890**. He creates the **Tabulating Machine Company**, which becomes **IBM**. Interface: input punched cards, output punched cards (paper); the rules are "wired" in the holes.

**Electronic computing**

- **1945 — Vannevar Bush's Memex**: a **proto-hypertext** system, an electromechanical device for reading a large self-contained library and for adding or following (collaboratively) **associative trails of links and notes**. It anticipates future HCI visions: head-mounted cameras, voice recognition, speech synthesis (the "Memex desk").
- **Colossus Mark II** — part of a war project to decipher German messages produced by **Enigma**.
- **ENIAC** (*Electronic Numerical Integrator and Computer*) — computed **ballistic trajectories**. Programs were defined by **connecting electrical circuits with patch cables and switches**.
- Early computers were considered **super-fast calculating machines**, the natural evolution of calculators. Punched cards provided both input and a rudimentary operating system. They were slow: results arrived hours or days later, and the machine stayed inactive between inputs.

> [!info] TWO FAMOUS WRONG PREDICTIONS
>«I think that there is no market for more than five computers on the Earth.» — Thomas J. Watson, president of IBM, early '40s.
>«There is no reason anyone would want a computer in their home.» — Ken Olsen, late '70s.

###### TOWARDS PERSONAL AND GRAPHICAL COMPUTING:

- **1965 — PDP-8** allows the transition from "computer room" to "desktop computer".
- **1965 — Olivetti Programma 101**, presented in New York, is described in the slides as **"the first personal computer"**. Interface: keyboard (command language) → thermal paper (text lines); computing rules in programs.
- **1973 — Xerox Alto** and **1981 — Xerox Star** (Xerox PARC) introduce the **desktop metaphor**.
- **1977 — Apple II**, described in the slides as **"the very first personal computer"**.
- **1984 — Commodore 64**, described as **the best-selling computer of all times**. Interface: keyboard (command language) → video (text lines).
- **1984 — the second Apple revolution**: the **graphic interface** and the **WIMP** interaction paradigm — **W**indows, **I**cons, **M**ouse, **P**ointer.
- **1985 — Windows**; **1991 — Linux**; then notebooks, **PDA** (*Personal Digital Assistant*) and **pervasive computing**.
- **1963 — Ivan Sutherland's Sketchpad**: CRT and pen devices; the **first example of a Graphical User Interface (GUI)** and the ancestor of modern **CAD** (computer-aided drafting).

> [!warning] EXAM TRAP
>The **first GUI** is **Sketchpad (1963)**, not the Macintosh. The **desktop metaphor** is Xerox PARC (Alto 1973, Star 1981). The **WIMP paradigm** is popularised by Apple in **1984**.
>The slides label both the Olivetti Programma 101 (1965) and the Apple II (1977) as "first personal computer": in a question, use the **date/context** as the discriminator.

###### POST-WIMP INTERFACES:

**Post-WIMP** interfaces (Van Dam, 1997) are **widgetless user interfaces**, including virtual reality, interfaces based on speech, gestures and physical controls. The lecture surveys the main families.

```mermaid
graph TD
    P["POST-WIMP<br/>(Van Dam, 1997)<br/>widgetless interfaces"] --> T["TOUCH SCREENS<br/>resistive · capacitive · infrared"]
    P --> G["GESTURE-BASED"]
    P --> V["VOICE"]
    P --> HA["HAPTIC"]
    P --> TA["TANGIBLE"]
    P --> N["NATURAL"]
    P --> O["ORGANIC"]
    P --> K["KINETIC"]
    P --> IM["IMMERSIVE<br/>VR · AR"]
    P --> B["BRAIN"]
```

- **Touch screens**
  - **Resistive**: used in restaurants, factories and hospitals because of its **high resistance to liquids and contaminants**.
  - **Capacitive**: the human body is an electrical conductor, so touching the surface **distorts the screen's electrostatic field**, measurable as a **change in capacitance**.
  - **Infrared**: beams of infrared rays are **interrupted by the user's finger**.
- **Gesture-based**: pointing-device gestures; need **tracking sensors or image processing**.
- **Voice user interfaces**: need **speech recognition**, either **speaker dependent** or **speaker independent**.
- **Haptic**: need **specialised hardware**; may require configuring **force feedback**.
- **Tangible**: the key idea is to give **physical forms to digital information**; the physical forms serve as both **representations and controls** for their digital counterparts (e.g. *SandScape*, 2004).
- **Natural**: a UI that is **effectively invisible**, or becomes invisible with successive learned interactions. "Natural" because the user can **quickly transition from novice to expert**; it refers to a **goal in the user experience** — the user feels "like a natural" — not to an inherent property of the interface.
- **Organic**: computers in **any way, shape, or form** (ubiquitous computing).
- **Kinetic**: beyond gesture — **implicit interaction**, **motion-aware computing**, **incidental interaction**.
- **Immersive**: **virtual reality** and **augmented reality**.
- **Brain interfaces**: presented as "the ultimate frontier".

The lecture closes with the shift **from UI to UX** — from *User Interface design* to *User eXperience design*.

___

###### QUICK RECALL

| Item | Answer |
|---|---|
| First GUI in history | Sketchpad, Ivan Sutherland, 1963 |
| WIMP | Windows, Icons, Mouse, Pointer |
| Desktop metaphor | Xerox Alto (1973) / Xerox Star (1981) |
| Memex | Vannevar Bush, 1945, proto-hypertext |
| Punched cards → IBM | Hermann Hollerith, 1889–1890 |
| First programs | Ada Lovelace, 1842 |
| Binary code / Boolean algebra | George Boole, 1854 |
| Post-WIMP | Van Dam, 1997, widgetless interfaces |
| Capacitive touch | Change in capacitance of the electrostatic field |
| Tangible UI | Physical forms as representations *and* controls |
| Natural UI | Invisible (or learned-invisible); "natural" is a UX goal |

___

###### EXAM TRAPS

> [!warning] WATCH OUT
>- **Input vs output**: input = user manipulates the system; output = system shows the effects.
>- **Interface ≠ only software**: it includes hardware (physical) and software (logical).
>- **Resistive** touch is chosen for dirty/wet environments; **capacitive** exploits the body's conductivity; **infrared** interrupts beams.
>- **Haptic** = force feedback; **tangible** = physical representation of digital data; **kinetic** = implicit/motion-aware.
>- **Natural** does not mean "no learning": it means fast novice → expert and an invisible-feeling interaction.