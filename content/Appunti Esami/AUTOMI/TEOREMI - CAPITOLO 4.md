
---
##### THEOREM 4.1 : A_DFA IS DECIDABLE - (PAGE 194)
#THEOREM19

**THESIS**: $A_{DFA} = \{\langle B,w\rangle \mid B \text{ is a DFA that accepts } w\}$ is a decidable language.

**PROOF IDEA**: Present a TM $M$ that decides $A_{DFA}$ by simulating $B$ on $w$.

**PROOF**: Define
$$M = \text{“On input } \langle B,w\rangle: \text{ simulate } B \text{ on } w; \text{ accept if the simulation ends in an accept state, reject otherwise.”}$$
$M$ first checks that the input properly encodes a DFA $B$ and a string $w$; if not, it rejects. It records $B$'s current state and position in $w$ on its tape, updates them according to $\delta$, and at the end accepts iff $B$ is in an accept state. The simulation halts because $B$ has finitely many states and $w$ is finite.

---

##### THEOREM 4.2 : A_NFA IS DECIDABLE - (PAGE 195)
#THEOREM20

**THESIS**: $A_{NFA} = \{\langle B,w\rangle \mid B \text{ is an NFA that accepts } w\}$ is a decidable language.

**PROOF**: Define
$$N = \text{“On input } \langle B,w\rangle:$$
1. Convert the NFA $B$ to an equivalent DFA $C$, using the construction of [[TEOREMI - CAPITOLO 1#THEOREM 1.39 EQUIVALENCE OF NFAs AND DFAs - (PAGE 55)|Theorem 1.39]].
2. Run the TM $M$ from [[TEOREMI - CAPITOLO 4#THEOREM 4.1 A_DFA IS DECIDABLE - (PAGE 194)|Theorem 4.1]] on $\langle C,w\rangle$.
3. Accept if $M$ accepts; otherwise reject.”

$N$ uses $M$ as a subroutine; since the conversion and $M$ both halt, $N$ decides $A_{NFA}$.

---

##### THEOREM 4.3 : A_REX IS DECIDABLE - (PAGE 196)
#THEOREM21

**THESIS**: $A_{REX} = \{\langle R,w\rangle \mid R \text{ is a regular expression that generates } w\}$ is a decidable language.

**PROOF**: Define
$$P = \text{“On input } \langle R,w\rangle:$$
1. Convert the regular expression $R$ to an equivalent NFA $A$, using the construction of [[TEOREMI - CAPITOLO 1#THEOREM 1.54 REGULAR EXPRESSION - (PAGE 66)|Theorem 1.54]].
2. Run the TM $N$ from [[TEOREMI - CAPITOLO 4#THEOREM 4.2 A_NFA IS DECIDABLE - (PAGE 195)|Theorem 4.2]] on $\langle A,w\rangle$.
3. Accept if $N$ accepts; otherwise reject.”

---
##### THEOREM 4.4 : E_DFA IS DECIDABLE - (PAGE 196)
#THEOREM22

**THESIS**: $E_{DFA} = \{\langle A\rangle \mid A \text{ is a DFA and } L(A) = \emptyset\}$ is a decidable language.

**PROOF**: A DFA accepts some string iff an accept state is reachable from the start state. Define
$$T = \text{“On input } \langle A\rangle:$$
1. Mark the start state of $A$.
2. Repeat until no new state is marked: mark any state that has a transition coming into it from a marked state.
3. If no accept state is marked, accept; otherwise reject.”

A state is marked iff it is reachable from the start, so $T$ accepts exactly when $L(A) = \emptyset$.

---

##### THEOREM 4.5 : EQ_DFA IS DECIDABLE - (PAGE 197)
#THEOREM23

**THESIS**: $EQ_{DFA} = \{\langle A,B\rangle \mid A,B \text{ are DFAs and } L(A)=L(B)\}$ is a decidable language.

**PROOF**: Construct a DFA $C$ whose language is the **symmetric difference**
$$L(C) = \bigl(L(A) \cap \overline{L(B)}\bigr) \cup \bigl(\overline{L(A)} \cap L(B)\bigr).$$
Then $L(C) = \emptyset$ iff $L(A) = L(B)$. Define
$$F = \text{“On input } \langle A,B\rangle:$$
1. Construct the DFA $C$ as above.
2. Run the TM $T$ from Theorem 4.4 on $\langle C\rangle$.
3. Accept if $T$ accepts; otherwise reject.”

The constructions for complementation, union, and intersection are algorithms, so $C$ can be built effectively.

![[figure4.6.svg]]

---
##### THEOREM 4.7 : A_CFG IS DECIDABLE - (PAGE 198)
#THEOREM24

**THESIS**: $A_{CFG} = \{\langle G,w\rangle \mid G \text{ is a CFG that generates } w\}$ is a decidable language.

**PROOF IDEA**: Trying all derivations blindly may not halt. Convert $G$ to Chomsky normal form: then every derivation of a string of length $n > 0$ has exactly $2n-1$ steps, and there are only finitely many such derivations.

**PROOF**: Define
$$S = \text{“On input } \langle G,w\rangle:$$
1. Convert $G$ to an equivalent grammar in Chomsky normal form.
2. List all derivations with $2n-1$ steps, where $n = |w|$; if $n = 0$, list all derivations with one step.
3. If any of these derivations generates $w$, accept; otherwise reject.”

Finitely many derivations are checked, so $S$ always halts.

---

##### THEOREM 4.8 : E_CFG IS DECIDABLE - (PAGE 199)
#THEOREM25

**THESIS**: $E_{CFG} = \{\langle G\rangle \mid G \text{ is a CFG and } L(G)=\emptyset\}$ is a decidable language.

**PROOF**: Define
$$R = \text{“On input } \langle G\rangle:$$
1. Mark all terminal symbols in $G$.
2. Repeat until no new variable gets marked: mark any variable $A$ for which $G$ has a rule $A \to U_1U_2\cdots U_k$ and each $U_i$ is already marked.
3. If the start variable is not marked, accept; otherwise reject.”

A variable is marked iff it can generate a string of terminals, so the start variable is unmarked iff $L(G) = \emptyset$.

---

##### THEOREM 4.11 : A_TM IS UNDECIDABLE - (PAGE 202)
#THEOREM26

**THESIS**: $A_{TM} = \{\langle M,w\rangle \mid M \text{ is a TM and } M \text{ accepts } w\}$ is undecidable.

**PROOF IDEA**: Assume a decider $H$ for $A_{TM}$. Build a TM $D$ that, on input $\langle M\rangle$, asks $H$ whether $M$ accepts its own description $\langle M\rangle$, and then does the opposite. Running $D$ on $\langle D\rangle$ forces $D$ to do the opposite of itself — a contradiction.

**PROOF**: Suppose $H$ decides $A_{TM}$:
$$H(\langle M,w\rangle) = \begin{cases} \text{accept} & \text{if } M \text{ accepts } w,\\ \text{reject} & \text{if } M \text{ does not accept } w. \end{cases}$$
Construct
$$D = \text{“On input } \langle M\rangle: \text{ run } H \text{ on } \langle M,\langle M\rangle\rangle; \text{ if } H \text{ accepts, reject; if } H \text{ rejects, accept.”}$$
Then:
- $H$ accepts $\langle M,w\rangle$ exactly when $M$ accepts $w$;
- $D$ rejects $\langle M\rangle$ exactly when $M$ accepts $\langle M\rangle$;
- in particular, $D$ rejects $\langle D\rangle$ exactly when $D$ accepts $\langle D\rangle$.

The last statement is impossible, so no decider $H$ for $A_{TM}$ exists.

###### THE DIAGONAL TABLE

List all Turing machines down the rows and their descriptions across the columns. The entry $(i,j)$ says whether $M_i$ accepts $\langle M_j\rangle$. The machine $D$ is built to **disagree with the diagonal**: it accepts $\langle M_i\rangle$ exactly when $M_i$ does not accept $\langle M_i\rangle$.

|        | $\langle M_1\rangle$ | $\langle M_2\rangle$ | $\langle M_3\rangle$ | $\cdots$ | $\langle D\rangle$ |
|--------|----------------------|----------------------|----------------------|----------|--------------------|
| $M_1$  | **acc**              | rej                  | acc                  | $\cdots$ | $\cdots$           |
| $M_2$  | rej                  | **rej**              | acc                  | $\cdots$ | $\cdots$           |
| $M_3$  | acc                  | acc                  | **rej**              | $\cdots$ | $\cdots$           |
| $\vdots$ | $\vdots$           | $\vdots$             | $\vdots$             | $\ddots$ | $\vdots$           |
| $D$    | rej                  | acc                  | acc                  | $\cdots$ | **?**              |

The diagonal entries (bold) are flipped in the row of $D$. But $D$ itself appears somewhere in the list, so its own diagonal entry would have to be **both accept and reject** — the contradiction.