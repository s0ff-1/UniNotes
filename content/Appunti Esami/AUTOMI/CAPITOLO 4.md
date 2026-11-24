
---
##### DECIDABLE LANGUAGES

 This section gives some examples of languages decidable by algorithms, focusing on problems concerning automata and grammars. We encode computational problems as languages: testing whether an object has a property becomes testing membership in a language. Showing that the language is decidable is the same as showing that the problem is decidable.

---
###### DECIDABLE PROBLEMS CONCERNING REGULAR LANGUAGES

**Acceptance for DFAs.** Let
$$A_{DFA} = \{\langle B,w\rangle \mid B \text{ is a DFA that accepts } w\}.$$

> [!info] THEOREM 4.1: $A_{DFA}$ is a decidable language.
> **Proof idea:** simulate $B$ on $w$ and accept iff the simulation ends in an accept state. The simulation halts because $B$ has finitely many states and $w$ is finite.

**Acceptance for NFAs.** Let
$$A_{NFA} = \{\langle B,w\rangle \mid B \text{ is an NFA that accepts } w\}.$$

> [!info] THEOREM 4.2: $A_{NFA}$ is a decidable language.
> **Proof idea:** convert the NFA $B$ to an equivalent DFA $C$ (Theorem 1.39), then run the decider for $A_{DFA}$ on $\langle C,w\rangle$.

**Acceptance for regular expressions.** Let
$$A_{REX} = \{\langle R,w\rangle \mid R \text{ is a regular expression that generates } w\}.$$

> [!info] THEOREM 4.3: $A_{REX}$ is a decidable language.
> **Proof idea:** convert $R$ to an equivalent NFA $A$ (Theorem 1.54), then run the decider for $A_{NFA}$ on $\langle A,w\rangle$.

Theorems 4.1–4.3 show that, for decidability, it makes no difference whether the input is given as a DFA, an NFA, or a regular expression: the machine can convert one encoding to another.

**Emptiness for DFAs.** Let
$$E_{DFA} = \{\langle A\rangle \mid A \text{ is a DFA and } L(A) = \emptyset\}.$$

> [!info] THEOREM 4.4: $E_{DFA}$ is a decidable language.
> **Proof idea:** mark the start state, then repeatedly mark any state reachable by a transition from a marked state. $L(A) \neq \emptyset$ iff an accept state gets marked. Accept iff no accept state is marked.

**Equivalence for DFAs.** Let
$$EQ_{DFA} = \{\langle A,B\rangle \mid A,B \text{ are DFAs and } L(A) = L(B)\}.$$

> [!info] THEOREM 4.5: $EQ_{DFA}$ is a decidable language.
> **Proof idea:** construct a DFA $C$ whose language is the **symmetric difference**
> $$L(C) = \bigl(L(A) \cap \overline{L(B)}\bigr) \cup \bigl(\overline{L(A)} \cap L(B)\bigr).$$
> Then $L(C) = \emptyset$ iff $L(A) = L(B)$. Test emptiness of $L(C)$ with Theorem 4.4.

##### THEOREMS LINKED:
- [[TEOREMI - CAPITOLO 4#THEOREM 4.1 A_DFA IS DECIDABLE - (PAGE 194)|THEOREM 4.1]]
- [[TEOREMI - CAPITOLO 4#THEOREM 4.2 A_NFA IS DECIDABLE - (PAGE 195)|THEOREM 4.2]]
- [[TEOREMI - CAPITOLO 4#THEOREM 4.3 A_REX IS DECIDABLE - (PAGE 196)|THEOREM 4.3]]
- [[TEOREMI - CAPITOLO 4#THEOREM 4.4 E_DFA IS DECIDABLE - (PAGE 196)|THEOREM 4.4]]
- [[TEOREMI - CAPITOLO 4#THEOREM 4.5 EQ_DFA IS DECIDABLE - (PAGE 197)|THEOREM 4.5]]

---
###### DECIDABLE PROBLEMS CONCERNING CONTEXT-FREE LANGUAGES

**Acceptance for CFGs.** Let
$$A_{CFG} = \{\langle G,w\rangle \mid G \text{ is a CFG that generates } w\}.$$

> [!info] THEOREM 4.7: $A_{CFG}$ is a decidable language.
> **Proof idea:** convert $G$ to **Chomsky normal form**. If $|w| = n > 0$, every derivation of $w$ has exactly $2n-1$ steps (and for $n=0$, one step). List all derivations of that length and accept iff one generates $w$. There are finitely many, so the machine halts.

**Emptiness for CFGs.** Let
$$E_{CFG} = \{\langle G\rangle \mid G \text{ is a CFG and } L(G) = \emptyset\}.$$

> [!info] THEOREM 4.8: $E_{CFG}$ is a decidable language.
> **Proof idea:** mark all terminal symbols. Repeatedly mark any variable $A$ for which there is a rule $A \to U_1\cdots U_k$ with all $U_i$ already marked. Accept iff the start variable is **not** marked.

> [!warning] $EQ_{CFG} = \{\langle G,H\rangle \mid L(G)=L(H)\}$ is **not** decidable. The symmetric-difference argument used for $EQ_{DFA}$ fails because CFLs are not closed under complementation or intersection. The proof uses reductions (Chapter 5).

> [!info] THEOREM 4.9 (skipped): Every context-free language is decidable.
> Together with the previous results, this gives the hierarchy
> $$\text{regular} \subsetneq \text{context-free} \subsetneq \text{decidable} \subsetneq \text{Turing-recognizable}.$$

##### THEOREMS LINKED:
- [[TEOREMI - CAPITOLO 4#THEOREM 4.7 A_CFG IS DECIDABLE - (PAGE 198)|THEOREM 4.7]]
- [[TEOREMI - CAPITOLO 4#THEOREM 4.8 E_CFG IS DECIDABLE - (PAGE 199)|THEOREM 4.8]]

---
##### UNDECIDABILITY

In this section we prove that there is a specific problem that is **algorithmically unsolvable**. Even ordinary problems, such as software verification, turn out to be unsolvable in general.

**The acceptance problem for TMs.** Let
$$A_{TM} = \{\langle M,w\rangle \mid M \text{ is a TM and } M \text{ accepts } w\}.$$

##### THE UNIVERSAL TURING MACHINE

$A_{TM}$ is **Turing-recognizable**: there is a **universal Turing machine** $U$ that simulates any TM $M$ starting from a description of $M$. It uses two tapes; by Theorem 3.13 this is equivalent to a single-tape machine.

###### ENCODING OF A TURING MACHINE

Let $M = (\Sigma, \Gamma, Q, \delta, q_{start}, q_{accept}, q_{reject})$, and set
$$n = |\Sigma|, \qquad m = |\Gamma|, \qquad s = |Q|.$$

Encode $M$ together with an input $w$ as
$$\langle M,w\rangle = (n)_2,\,(m)_2,\,(s)_2,\,\langle\delta\rangle,\,w,$$
where $(n)_2$, $(m)_2$, $(s)_2$ are the numbers written in binary and $\langle\delta\rangle$ is a sequence of encoded rules.

Each rule is encoded as
$$R = \bigl((q,a),(r,b,z)\bigr), \qquad z \in \{L,R\},$$
meaning: in state $q$ reading $a$, write $b$, move the head in direction $z$, and go to state $r$.

A **configuration** is encoded as $a\,q\,b$: the tape contains $ab$, the head is on the first symbol of $b$, and the machine is in state $q$.

###### SIMULATION BY $U$

$U$ uses two tapes:

- **Tape 1:** the description $\langle M\rangle$, never changed;
- **Tape 2:** the current configuration of $M$.

On input $\langle M,w\rangle$:

1. Initially write $\langle q_{start}w\rangle$ on tape 2.
2. At each step, read the configuration $\langle a\,q\,b_1b_2\cdots\rangle$ on tape 2.
3. Search tape 1 for a rule of the form $((q,x),(r,y,z))$ with $x = b_1$.
4. Update the configuration on tape 2 according to the rule: write $y$, move the head in direction $z$, change the state to $r$.
5. If the new configuration is **accepting**, accept; if it is **rejecting**, reject.

Thus $U$ accepts exactly when $M$ accepts $w$, so $U$ recognizes $A_{TM}$. It does **not** decide it: if $M$ loops on $w$, $U$ loops too.

---
##### THE DIAGONALIZATION METHOD

To prove that some problems are unsolvable, we need a way to compare the sizes of infinite sets. **Diagonalization**, introduced by Cantor, does exactly that; the same idea then proves that $A_{TM}$ is undecidable.

**Correspondence and countability:** A function $f: A \to B$ is **one-to-one** if $f(a) \neq f(a')$ whenever $a \neq a'$, and **onto** if every $b \in B$ equals $f(a)$ for some $a \in A$.
A **correspondence** is a function that is both one-to-one and onto. Two sets have the **same size** if a correspondence exists between them.

A set is **countable** if it is finite or if it is in correspondence with $\mathbb{N}$. Otherwise it is **uncountable**.

Examples:
- the even integers are countable, via $f(n) = 2n$;
- the set $\{0,1\}^*$ of all strings is countable: list strings by length, and lexicographically within each length;
- $\mathbb{N} \times \mathbb{N}$ is countable.

> [!info] KEY IDEA:
> A set is countable if its elements can be **listed**: $a_1, a_2, a_3, \dots$ (possibly with repetitions). A set is uncountable if **no** such list can contain all its elements.

**Cantor's diagonal argument.** The set $\mathbb{R}$ of real numbers is **uncountable**.

*Proof.* Suppose, for contradiction, that $\mathbb{R}$ is countable, so its elements can be listed as
$$r_1, r_2, r_3, \dots$$
Write each $r_i$ as an infinite decimal:
$$r_i = 0.d_{i1}d_{i2}d_{i3}\cdots$$
Construct a new real $x = 0.x_1x_2x_3\cdots$ by changing the diagonal digits:
$$x_i = \begin{cases} 1 & \text{if } d_{ii} \neq 1,\\ 2 & \text{if } d_{ii} = 1. \end{cases}$$
Then $x$ differs from $r_i$ in the $i$-th decimal digit, for every $i$. So $x$ is a real number that is not in the list — contradiction. Hence $\mathbb{R}$ is uncountable. $\square$

**Turing machines are countable, languages are not:** Every TM has a finite description, i.e. a string over a finite alphabet. The set of all strings is countable, so the set of all Turing machines is **countable**.

A language $L \subseteq \Sigma^*$ is determined by its **characteristic sequence**: an infinite binary sequence saying, for each string, whether it belongs to $L$. The set of all infinite binary sequences is uncountable (the same diagonal argument as above). Therefore the set of all languages is **uncountable**.

Since there are only countably many Turing machines but uncountably many languages, **most languages are not recognized by any Turing machine**. In particular, there exist languages that are not Turing-recognizable.

**The diagonal table for $A_{TM}$.** The proof of Theorem 4.11 uses the same trick in a “computability” form. List all Turing machines down the rows and their descriptions across the columns:

|          | $\langle M_1\rangle$ | $\langle M_2\rangle$ | $\langle M_3\rangle$ | $\cdots$ | $\langle D\rangle$ |
|----------|----------------------|----------------------|----------------------|----------|--------------------|
| $M_1$    | **acc**              | rej                  | acc                  | $\cdots$ | $\cdots$           |
| $M_2$    | rej                  | **rej**              | acc                  | $\cdots$ | $\cdots$           |
| $M_3$    | acc                  | acc                  | **rej**              | $\cdots$ | $\cdots$           |
| $\vdots$ | $\vdots$             | $\vdots$             | $\vdots$             | $\ddots$ | $\vdots$           |
| $D$      | rej                  | acc                  | acc                  | $\cdots$ | **?**              |

The entry $(i,j)$ says whether $M_i$ accepts $\langle M_j\rangle$. The **diagonal** is the case where a machine is run on its own description.

Now build a machine $D$ that **flips the diagonal**:
$$D \text{ accepts } \langle M_i\rangle \iff M_i \text{ does not accept } \langle M_i\rangle.$$
If a decider $H$ for $A_{TM}$ existed, $D$ would be a Turing machine, so $D$ itself would appear somewhere in the list — say as $M_k$. But then the diagonal entry for $D$ would have to satisfy
$$D \text{ accepts } \langle D\rangle \iff D \text{ does not accept } \langle D\rangle,$$
which is impossible. This is exactly Cantor's “change the diagonal” argument, applied to the table of Turing machines.

> [!info] THEOREM 4.11: $A_{TM}$ is undecidable.
> **Proof idea:** assume a decider $H$ for $A_{TM}$. Build a TM $D$ that, on input $\langle M\rangle$, runs $H$ on $\langle M,\langle M\rangle\rangle$ and does the **opposite**. Running $D$ on its own description $\langle D\rangle$ yields a contradiction: $D$ accepts $\langle D\rangle$ iff $D$ does not accept $\langle D\rangle$. Hence $H$ cannot exist.

##### RECOGNIZABILITY AND CO-RECOGNIZABILITY

A language is **co-Turing-recognizable** if its complement is Turing-recognizable.

> [!info] THEOREM 4.22: A language is decidable if and only if it is Turing-recognizable and co-Turing-recognizable.
> **Proof idea:** if $L$ is decidable, then $L$ and $\overline{L}$ are both recognizable. Conversely, run the recognizers for $L$ and $\overline{L}$ in parallel on $w$: exactly one of the two languages contains $w$, so one of the two machines must eventually accept. Accept if the recognizer for $L$ accepts, reject if the recognizer for $\overline{L}$ accepts.

> [!info] COROLLARY 4.23: $\overline{A_{TM}}$ is not Turing-recognizable.
> **Proof:** $A_{TM}$ is Turing-recognizable. If $\overline{A_{TM}}$ were also Turing-recognizable, Theorem 4.22 would make $A_{TM}$ decidable, contradicting Theorem 4.11.

##### THEOREMS LINKED:
- [[TEOREMI - CAPITOLO 4#THEOREM 4.11 A_TM IS UNDECIDABLE - (PAGE 202)|THEOREM 4.11]]

---