
___

##### REDUCIBILITY

A **reduction** is a way of converting one problem into another in such a way that a solution to the second problem can be used to solve the first. Reductions appear constantly in everyday life: finding your way around a new city reduces to obtaining a map of the city; travelling from Boston to Paris reduces to buying a plane ticket, which reduces to earning the money for that ticket, which reduces to finding a job. They appear in mathematics as well: measuring the area of a rectangle reduces to measuring its length and width, and solving a system of linear equations reduces to inverting a matrix.

Reducibility always involves **two** problems, which we call $A$ and $B$: if $A$ reduces to $B$, a solution to $B$ can be used to solve $A$. Note that reducibility says nothing about solving $A$ or $B$ alone, but only about the solvability of $A$ **in the presence of** a solution to $B$. In this sense, when $A$ reduces to $B$, solving $A$ cannot be harder than solving $B$.

In computability theory this principle has two equivalent forms:
- if $A$ reduces to $B$ and $B$ is **decidable**, then $A$ is decidable;
- equivalently, if $A$ is **undecidable** and $A$ reduces to $B$, then $B$ is undecidable.

The second form is the key to this whole chapter: to prove that a new problem is undecidable, we show that some problem already known to be undecidable reduces to it.

---

##### UNDECIDABLE PROBLEMS FROM LANGUAGE THEORY

In Chapter 4 we proved that
$$A_{TM} = \{\langle M,w\rangle \mid M \text{ is a TM and } M \text{ accepts } w\}$$
is undecidable ([[TEOREMI - CAPITOLO 4#THEOREM 4.11 A_TM IS UNDECIDABLE - (PAGE 202)|THEOREM 4.11]]). We now use that result as a starting point to prove the undecidability of related problems, all of them concerning Turing machines.

###### THE HALTING PROBLEM

Let
$$HALT_{TM} = \{\langle M,w\rangle \mid M \text{ is a TM and } M \text{ halts on input } w\}.$$

This is the problem of determining whether a Turing machine **halts** — that is, accepts or rejects, as opposed to looping — on a given input. It is widely known as the **halting problem**.

A direct simulation of $M$ on $w$ does **not** give a decider: if $M$ loops on $w$, the simulation never terminates and the machine never answers. The way out is to reduce $A_{TM}$ to $HALT_{TM}$: with a hypothetical decider $R$ for $HALT_{TM}$ we first test whether $M$ halts on $w$ at all, and only in that case we proceed with the simulation, now with no danger of looping.

> [!info] THEOREM 5.1: $HALT_{TM}$ is undecidable.
> **Proof idea:** assume that a TM $R$ decides $HALT_{TM}$ and construct a TM $S$ that decides $A_{TM}$. On input $\langle M,w\rangle$, $S$ runs $R$ on $\langle M,w\rangle$: if $R$ rejects, then $M$ does not halt on $w$, so $S$ rejects; if $R$ accepts, $S$ simulates $M$ on $w$ (which is now guaranteed to halt) and accepts iff $M$ accepts. Since $A_{TM}$ is undecidable, such an $R$ cannot exist.

###### EMPTINESS OF A TURING MACHINE'S LANGUAGE

Let
$$E_{TM} = \{\langle M\rangle \mid M \text{ is a TM and } L(M)=\emptyset\}.$$

Running a hypothetical decider $R$ for $E_{TM}$ directly on $\langle M\rangle$ is not enough. If $R$ accepts, we know that $L(M)=\emptyset$ and therefore that $M$ does not accept $w$; but if $R$ rejects, all we know is that $M$ accepts **some** string, not necessarily $w$.

The reduction modifies the input machine instead. Given $\langle M,w\rangle$, we build a machine $M_1$ that **rejects every string except $w$**, and on input $w$ behaves exactly as $M$ does:
1. if $x \neq w$, reject;
2. if $x = w$, run $M$ on $w$ and accept iff $M$ accepts.

Then $L(M_1) = \{w\}$ if $M$ accepts $w$, and $L(M_1) = \emptyset$ otherwise. So the answer to "$L(M_1) = \emptyset$?" is the **opposite** of the answer to "$M$ accepts $w$?".

> [!warning] $M_1$ is constructed **only** to be described and fed to the hypothetical decider $R$; it is never run. This avoids a common confusion in all reductions of this kind.

> [!info] THEOREM 5.2: $E_{TM}$ is undecidable.
> **Proof idea:** show $A_{TM} \le_m \overline{E_{TM}}$. Given $\langle M,w\rangle$, construct $M_1$ as above. Then $M$ accepts $w$ iff $L(M_1) \neq \emptyset$, so a decider for $E_{TM}$ (with its answer inverted) would decide $A_{TM}$.

###### EQUIVALENCE OF TWO TURING MACHINES

Let
$$EQ_{TM} = \{\langle M_1,M_2\rangle \mid M_1,M_2 \text{ are TMs and } L(M_1) = L(M_2)\}.$$

This time the reduction starts from $E_{TM}$, because emptiness is the **special case** of equivalence in which one of the two languages is fixed to $\emptyset$: given a machine $M$, compare it with a machine $M_1$ that rejects everything. Then $L(M) = L(M_1)$ exactly when $L(M) = \emptyset$.

> [!info] THEOREM 5.4: $EQ_{TM}$ is undecidable.
> **Proof idea:** show $E_{TM} \le_m EQ_{TM}$. Given $\langle M\rangle$, build $M_1$ that rejects every input and output $\langle M,M_1\rangle$. A decider for $EQ_{TM}$ would then decide $E_{TM}$, which is undecidable by Theorem 5.2.

###### THEOREMS LINKED:
- [[TEOREMI - CAPITOLO 5#THEOREM 5.1 HALT_TM IS UNDECIDABLE - (PAGE 216)|THEOREM 5.1]]
- [[TEOREMI - CAPITOLO 5#THEOREM 5.2 E_TM IS UNDECIDABLE - (PAGE 217)|THEOREM 5.2]]
- [[TEOREMI - CAPITOLO 5#THEOREM 5.4 EQ_TM IS UNDECIDABLE - (PAGE 220)|THEOREM 5.4]]

---

##### MAPPING REDUCIBILITY

Until now reducibility has been used informally: "if we had a decider for $B$, we could decide $A$". In this section we **formalize** the notion. The choice of formalism depends on the application; here we use a simple type called **mapping reducibility**, which is strong enough to prove non-recognizability as well, and which will be reused in complexity theory.

###### COMPUTABLE FUNCTIONS

A Turing machine **computes a function** by starting with the input of the function on its tape and halting with the output on its tape.

> [!example] DEFINITION:
> A function $f: \Sigma^* \to \Sigma^*$ is **computable** if some Turing machine $M$, on every input $w$, halts with just $f(w)$ on its tape.

> [!info] EXAMPLE 1:
> All the usual arithmetic operations on integers are computable. For example, a machine can take the input $\langle m,n\rangle$ and return $m+n$.

> [!info] EXAMPLE 2:
> Computable functions may also be **transformations of machine descriptions**: a function $f$ takes an input $w = \langle M\rangle$ and returns the description $\langle M'\rangle$ of a machine $M'$ that recognizes the same language as $M$ but never moves its head off the left-hand end of the tape. The function returns $\varepsilon$ if $w$ is not a legal encoding of a Turing machine. This example matters because every reduction we write is exactly a computable transformation of descriptions of this kind.

###### FORMAL DEFINITION OF MAPPING REDUCIBILITY

> [!example] DEFINITION:
> A language $A$ is **mapping reducible** to a language $B$, written
> $$A \le_m B,$$
> if there is a computable function $f: \Sigma^* \to \Sigma^*$ such that, for every $w \in \Sigma^*$,
> $$w \in A \iff f(w) \in B.$$
> The function $f$ is called the **reduction** from $A$ to $B$.

```mermaid
graph LR
    subgraph A["A"]
        w["w"]
    end

    subgraph B["B"]
        fw["f(w)"]
    end

    w -->|"f"| fw
```

To test whether $w \in A$ we compute $f(w)$ and test whether $f(w) \in B$: membership in $A$ is **converted** into membership in $B$ without solving either problem. For improperly formed inputs we assume that $f$ maps them to strings outside $B$; this is a convention, not an extra requirement.

###### REDUCTIONS AND DECIDABILITY

> [!info] THEOREM 5.22: If $A \le_m B$ and $B$ is decidable, then $A$ is decidable.
> **Proof idea:** let $M$ decide $B$ and $f$ be the reduction. On input $w$, compute $f(w)$ and run $M$ on it; accept iff $M$ accepts. Since $w \in A \iff f(w) \in B$, this decides $A$.

> [!info] COROLLARY 5.23: If $A \le_m B$ and $A$ is undecidable, then $B$ is undecidable.
> **Proof:** contrapositive of Theorem 5.22.

The proofs of the previous section can now be reread as concrete mapping reductions:

> [!info] EXAMPLE 3:
> The reduction of Theorem 5.1 gives $A_{TM} \le_m HALT_{TM}$. The function $F$ on input $\langle M,w\rangle$ builds the machine $M'$ that on input $x$ runs $M$ on $x$, accepts if $M$ accepts and **loops** if $M$ rejects; then it outputs $\langle M',w\rangle$. Hence $\langle M,w\rangle \in A_{TM}$ iff $\langle M',w\rangle \in HALT_{TM}$.

> [!info] EXAMPLE 4:
> The reduction of Theorem 5.4 gives $E_{TM} \le_m EQ_{TM}$: the function maps $\langle M\rangle$ to $\langle M,M_1\rangle$, where $M_1$ is the machine that rejects every input.

> [!warning] $E_{TM}$ is the subtle case. The construction of Theorem 5.2 gives a function that maps $\langle M,w\rangle$ to $\langle M_1\rangle$ with $L(M_1) \neq \emptyset$ iff $M$ accepts $w$: this is a mapping reduction from $A_{TM}$ to $\overline{E_{TM}}$, **not** to $E_{TM}$. It still proves that $E_{TM}$ is undecidable, because decidability is not affected by complementation, but it is **not** a mapping reduction $A_{TM} \le_m E_{TM}$ — and in fact no such reduction exists. This sensitivity to complementation is precisely what makes mapping reducibility useful for proving **non-recognizability**.

###### REDUCTIONS AND RECOGNIZABILITY

> [!info] THEOREM 5.28: If $A \le_m B$ and $B$ is Turing-recognizable, then $A$ is Turing-recognizable.
> **Proof idea:** same as Theorem 5.22, with recognizers in place of deciders: on input $w$, compute $f(w)$ and run the recognizer for $B$ on it.

> [!info] COROLLARY 5.29: If $A \le_m B$ and $A$ is not Turing-recognizable, then $B$ is not Turing-recognizable.
> **Proof:** contrapositive of Theorem 5.28.

> [!info] OBSERVATION:
> The definition of mapping reducibility is symmetric with respect to complementation: $A \le_m B$ means the same as $\overline{A} \le_m \overline{B}$, because the same function $f$ works. So, to prove that $B$ is not Turing-recognizable, it is enough to show $\overline{A_{TM}} \le_m B$, i.e. $A_{TM} \le_m \overline{B}$.

###### $EQ_{TM}$ IS NEITHER RECOGNIZABLE NOR CO-RECOGNIZABLE

Recall from Chapter 4 that a language is decidable iff it is both Turing-recognizable and co-Turing-recognizable, and that $\overline{A_{TM}}$ is not Turing-recognizable ([[CAPITOLO 4#RECOGNIZABILITY AND CO-RECOGNIZABILITY|Chapter 4]]). Both facts are used here.

> [!info] THEOREM 5.30: $EQ_{TM}$ is neither Turing-recognizable nor co-Turing-recognizable.
> **Proof idea:** two reductions from $A_{TM}$, differing only in the first of the two machines.
> 	1. **Not recognizable.** On input $\langle M,w\rangle$, build $M_1$ that rejects every input and $M_2$ that on any input runs $M$ on $w$ and accepts if $M$ accepts. Then $M$ accepts $w$ iff $L(M_2) = \Sigma^* \neq \emptyset = L(M_1)$, so the function is a reduction $A_{TM} \le_m \overline{EQ_{TM}}$, i.e. $\overline{A_{TM}} \le_m EQ_{TM}$. Since $\overline{A_{TM}}$ is not recognizable, $EQ_{TM}$ is not recognizable.
> 	2. **Not co-recognizable.** Build $M_1$ that **accepts** every input and the same $M_2$ as above. Now $M$ accepts $w$ iff $L(M_1) = L(M_2) = \Sigma^*$, so this is a reduction $A_{TM} \le_m EQ_{TM}$, hence $\overline{A_{TM}} \le_m \overline{EQ_{TM}}$. Therefore $\overline{EQ_{TM}}$ is not recognizable, i.e. $EQ_{TM}$ is not co-Turing-recognizable.

###### THEOREMS LINKED:
- [[TEOREMI - CAPITOLO 5#THEOREM 5.22 REDUCTIONS PRESERVE DECIDABILITY - (PAGE 236)|THEOREM 5.22]]
- [[TEOREMI - CAPITOLO 5#COROLLARY 5.23 REDUCTIONS PRESERVE UNDECIDABILITY - (PAGE 236)|COROLLARY 5.23]]
- [[TEOREMI - CAPITOLO 5#THEOREM 5.28 REDUCTIONS PRESERVE RECOGNIZABILITY - (PAGE 237)|THEOREM 5.28]]
- [[TEOREMI - CAPITOLO 5#COROLLARY 5.29 REDUCTIONS PRESERVE NON-RECOGNIZABILITY - (PAGE 238)|COROLLARY 5.29]]
- [[TEOREMI - CAPITOLO 5#THEOREM 5.30 EQ_TM IS NEITHER RECOGNIZABLE NOR CO-RECOGNIZABLE - (PAGE 238)|THEOREM 5.30]]

---

##### GÖDEL'S INCOMPLETENESS THEOREMS

> [!info] SOURCE:
> This section is **not in Sipser**. It follows lecture 16 and §3.6 of the course notes, and uses the undecidability of $HALT_{TM}$ from §5.1.

At the beginning of the 20th century, at the International Congress of Mathematicians in Paris, **David Hilbert** presented the 23 problems on which, in his view, mathematical research would be based for the following century. His goal was the **formalization of mathematics**: rewriting its foundations in **first-order logic** — variables $x,y$, connectives $\lor,\land,\neg,\to$ — on top of axioms such as those of Peano for $\mathbb{N}$ or of Zermelo–Fraenkel for sets. The aim was a **proof system**, an algorithmic procedure generating every possible theorem, and the proof that this system is:
1. **consistent**: it cannot derive contradictions;
2. **complete**: it can decide every statement;
3. **decidable**: an algorithm exists that determines the truth or falsity of every statement.

This is **Hilbert's programme**. In 1931 **Kurt Gödel** proved that no system powerful enough to contain arithmetic can be **both consistent and complete**: the **first incompleteness theorem**. Turing then showed that no such system is **decidable** either, since otherwise it could be used to decide $HALT_{TM}$: the third requirement fails as well. Between the two remaining properties we care much more about **consistency**: we can accept that some true statements are unprovable, but not that the system derives both a statement and its negation. Gödel also proved a **second incompleteness theorem**: no consistent system can prove **its own consistency**. Hence we can only hope that **ZFC**, the system used for the foundations of mathematics, is consistent — which, by the first theorem, makes it incomplete.

> [!example] DEFINITION: PROOF SYSTEM
> A logical system $\Pi$ is a **proof system** if:
> 	1. it has a set of **logical rules** through which deductions are made;
> 	2. every statement $x$ has an **encoding** $\langle x\rangle$, a finite string;
> 	3. every proof $\pi$ has an **encoding** $\langle\pi\rangle$, a finite string;
> 	4. there is a **decider** $V_\Pi$ such that, for every $\langle x,\pi\rangle \in \Sigma^*$, $\langle x,\pi\rangle \in L(V_\Pi)$ iff $\pi$ is a valid proof of $x$ in $\Pi$.

> [!example] DEFINITION:
> A statement $\langle x\rangle \in \Sigma^*$ is:
> 	1. **provable** in $\Pi$ iff there exists $\langle\pi\rangle$ with $\langle x,\pi\rangle \in L(V_\Pi)$;
> 	2. **independent** of $\Pi$ iff neither $x$ nor $\neg x$ is provable in $\Pi$.
>
> A proof system $\Pi$ is:
> 	1. **consistent** if for every $x$ at most one of $x$ and $\neg x$ is provable;
> 	2. **valid** (or *sound*) if every provable statement is true;
> 	3. **complete** if for every $x$ at least one of $x$ and $\neg x$ is provable;
> 	4. **incomplete** if it is not complete, i.e. if some statement is independent.

> [!info] NOTE ON COMPLETENESS:
> For a **valid** system this definition is equivalent to "every true statement is provable": if $x$ is true then $\neg x$ cannot be provable (it would be true), so completeness forces $x$ to be provable. For systems that are not valid the two notions differ, and the definition above is the one used in the course.

> [!info] OBSERVATIONS:
> 	1. If $\Pi$ is **valid** then it is **consistent**: a proof of $x$ makes $x$ true, so $\neg x$ is false and cannot be provable.
> 	2. If $\Pi$ is **consistent and complete**, then for every $x$ **exactly one** of $x$ and $\neg x$ is provable.
> 	3. If $\Pi$ is **valid and complete**, then for every $x$ exactly one of $x$ and $\neg x$ is provable, **and it is the true one**.

> [!info] TARSKI:
> Completeness is not impossible in general: **Tarski's system** of elementary geometry (real closed fields) is valid, complete and decidable. The incompleteness theorems therefore do not say that mathematics cannot be formalized, but that **every system strong enough to contain arithmetic** must fail. The lecture also stresses that the notion of **truth** is what we would like to eliminate from the picture: this is the starting point of Tarski's undefinability of truth, which we will treat separately.

The bridge to computability is that a system able to contain arithmetic can **describe the computation of a Turing machine**. From the verifier $V_\Pi$ we can build two machines.

> [!info] THE PROVER:
> $$P_\Pi = \text{“On input } \langle x\rangle:$$
> 1. For every $k = 1,2,3,\dots$:
> 2. For every $\pi$ with $|\pi| = k$:
> 3. If $V_\Pi(\langle x,\pi\rangle)$ accepts, **return** $\pi$.”
>
> $P_\Pi$ is a **prover**, not a decider: it halts exactly when it finds a proof. Hence it **recognizes**
> $$L_{PROVABLE} = \{\langle x\rangle \mid x \text{ is provable in } \Pi\}.$$

> [!info] THE TRUTH MACHINE:
> $$R_\Pi = \text{“On input } \langle x\rangle:$$
> 4. For every $k = 1,2,3,\dots$:
> 5. For every $\pi$ with $|\pi| = k$:
> 6. If $V_\Pi(\langle x,\pi\rangle)$ accepts, **accept**.
> 7. If $V_\Pi(\langle\neg x,\pi\rangle)$ accepts, **reject**.”
>
> Whether $R_\Pi$ is a decider depends on $\Pi$:
> 	1. if $\Pi$ is **valid**, whenever $R_\Pi$ halts its answer is **correct**;
> 	2. if $\Pi$ is **complete**, at least one of $x$ and $\neg x$ has a proof, so $R_\Pi$ always halts: it is a **decider**;
> 	3. if $\Pi$ is **valid and complete**, then $R_\Pi(\langle x\rangle)$ accepts iff $x$ is **true**, so $R_\Pi$ decides the set of true statements.

> [!info] PROPOSITION: NO SYSTEM IS BOTH VALID AND COMPLETE.
> **Proof idea:** if $\Pi$ is valid and complete, $R_\Pi$ decides truth. Then
> $$D(\langle M,w\rangle) = R_\Pi(\langle\text{“}M(w) \neq \infty\text{”}\rangle)$$
> would decide $HALT_{TM}$, contradicting Theorem 5.1. Hence $\Pi$ cannot be both valid and complete.

> [!info] LEMMA: EXECUTION TRACES ARE PROVABLE.
> If a TM $M$ on input $w$ has an **execution trace of $t \ge 1$ steps**, then $\Pi$ has a proof of the statement describing it.
>
> **Proof idea:** arithmetic can encode the initial configuration and the configuration reached after $t$ steps, and each step is justified by the rules of $\Pi$. In particular, if $M(w)$ **halts**, then the statement "$M(w) \neq \infty$" is provable.

> [!info] THEOREM: FIRST INCOMPLETENESS THEOREM.
> If $\Pi$ is a proof system powerful enough to contain arithmetic and $\Pi$ is **consistent**, then $\Pi$ is **incomplete**.
>
> **Proof idea:** build the diagonal machine
> $$D = \text{“On input } \langle M\rangle:$$
> 8. For every $k = 1,2,3,\dots$:
> 9. For every $\pi$ with $|\pi| = k$:
> 10. If $\pi$ proves “$M(\langle M\rangle) \neq \infty$”, enter a **voluntary loop**.
> 11. If $\pi$ proves “$M(\langle M\rangle) = \infty$”, **halt**.”
>
>If “$D(\langle D\rangle) = \infty$” were provable, $D$ would halt, and the lemma would give a proof of “$D(\langle D\rangle) \neq \infty$”. If “$D(\langle D\rangle) \neq \infty$” were provable, $D$ would loop, and the (syntactic) loop would give a proof of “$D(\langle D\rangle) = \infty$”. In both cases $\Pi$ would be inconsistent, so by consistency neither statement is provable. Since $D$ then never finds a proof, it loops forever: **“$D(\langle D\rangle) = \infty$” is true but unprovable**, and this is the independent statement.

**DIAGONAL MACHINE**:

```mermaid
graph TD
    start(( )) --> k["k = 1"]
    k --> gather["for every π with |π| = k"]
    gather --> pos{"π proves M(⟨M⟩) ≠ ∞ ?"}
    pos -->|yes| loop["voluntary loop"]
    pos -->|no| neg{"π proves M(⟨M⟩) = ∞ ?"}
    neg -->|yes| halt(((halt)))
    neg -->|no| next["k = k + 1"]
    next --> gather

    style start fill:none,stroke:none
```

> [!info] THEOREM: SECOND INCOMPLETENESS THEOREM.
> If $\Pi$ is a proof system powerful enough to contain arithmetic and $\Pi$ is consistent, then $\Pi$ cannot prove the statement "$\Pi$ is consistent".
>
> **Proof idea:** assume consistency. The argument of the first theorem then gives
> $$\text{“}\Pi \text{ is consistent”} \implies \text{“}D(\langle D\rangle) = \infty\text{”,}$$
> and this implication is itself **provable inside** $\Pi$, because $\Pi$ can formalize the diagonal construction. If $\Pi$ also proved its own consistency, modus ponens would give a proof of “$D(\langle D\rangle) = \infty$” — which the first theorem shows to be unprovable. Hence “$\Pi$ is consistent” is not provable in $\Pi$.

> [!warning] FORMALIZATION:
> The delicate step is that the implication above is provable inside $\Pi$ (the proof predicate must itself be formalizable). This is the content of the **derivability conditions**; the lecture uses this step explicitly but does not dwell on it.

> [!info] COROLLARY:
> If $\Pi$ is powerful enough to contain arithmetic and consistent, then $\Pi$ is **incomplete** and cannot prove **its own consistency**. This applies both to **ZFC** and to **Peano arithmetic**: we can only assume their consistency from the outside, and they must leave some true statements unprovable.

###### THEOREMS LINKED:
- [[TEOREMI - CAPITOLO 5#PROPOSITION VALID AND COMPLETE SYSTEMS - (COURSE NOTES, PAGE 116)|PROPOSITION — VALID AND COMPLETE]]
- [[TEOREMI - CAPITOLO 5#LEMMA EXECUTION TRACES ARE PROVABLE - (COURSE NOTES, PAGE 117)|LEMMA — EXECUTION TRACES]]
- [[TEOREMI - CAPITOLO 5#THEOREM FIRST INCOMPLETENESS THEOREM - (COURSE NOTES, PAGE 118)|FIRST INCOMPLETENESS THEOREM]]
- [[TEOREMI - CAPITOLO 5#THEOREM SECOND INCOMPLETENESS THEOREM - (COURSE NOTES, PAGE 119)|SECOND INCOMPLETENESS THEOREM]]
- [[TEOREMI - CAPITOLO 5#COROLLARY CONSISTENCY, COMPLETENESS AND SELF-CONSISTENCY - (COURSE NOTES, PAGE 119)|COROLLARY — CONSISTENCY]]