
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

> [!info] NOT IN SIPSER:
> This section goes beyond the book. It follows the course notes (Chapter 3, §3.6) and uses the undecidability of $HALT_{TM}$ from §5.1 to prove both incompleteness theorems.

At the beginning of the 20th century, at the International Congress of Mathematicians in Paris, **David Hilbert** presented the 23 problems on which, in his view, mathematical research would be based for the following century. Among his goals was the **formalization of mathematics**: rewriting its foundations in terms of logical truths and rigorous rules, i.e. building a logical system — an algorithmic procedure generating every possible theorem from the axioms — and proving that this system is:
1. **consistent**: it cannot derive contradictions;
2. **complete**: it can prove every true statement;
3. **decidable**: an algorithm exists that determines the truth or falsity of every statement.

This programme is known as **Hilbert's programme**: the hope that mathematics could rest on perfectly solid, mechanically verifiable foundations.

In 1931 **Kurt Gödel** proved a result that destroyed this hope: no logical system powerful enough to contain arithmetic — hence every system of interest — can be **both consistent and complete**. This is the **first incompleteness theorem**. Turing later showed that no such system is **decidable** either, since otherwise it could be used to decide $HALT_{TM}$: the third requirement of Hilbert fails as well. Between the two remaining properties we care much more about **consistency**: we can reluctantly accept that some true statements are unprovable, but not that the system derives both a statement and its negation.

Gödel also proved a **second incompleteness theorem**: no consistent system can prove **its own consistency**. Consequently we can only hope that **ZFC** (Zermelo–Fraenkel with the Axiom of Choice), the system used for the foundations of mathematics, is consistent — which, by the first theorem, makes it incomplete.

> [!example] DEFINITION: PROOF SYSTEM
> A logical system $\Pi$ is a **proof system** if:
> 	1. it has a set of **logical rules** through which deductions are made;
> 	2. every proof $w$ that $\Pi$ can produce has an **encoding** $\langle w\rangle$ describing it;
> 	3. there is a **decider** $V_\Pi$ such that, for every $\langle x,w\rangle \in \Sigma^*$, $\langle x,w\rangle \in L(V_\Pi)$ iff $w$ is a proof in $\Pi$ of the statement $x$.

> [!example] DEFINITION:
> A statement $\langle x\rangle \in \Sigma^*$ is:
> 	4. **provable** in $\Pi$ iff there exists $\langle w\rangle \in \Sigma^*$ with $\langle x,w\rangle \in L(V_\Pi)$;
> 	5. **independent** of $\Pi$ iff neither $x$ nor $\neg x$ is provable in $\Pi$.
>
> A proof system $\Pi$ is:
> 	6. **consistent** if for every $x$ at most one of $x$ and $\neg x$ is provable;
> 	7. **sound** if every provable statement is true;
> 	8. **complete** if every true statement is provable;
> 	9. **incomplete** if some statement is independent.

> [!info] OBSERVATION:
> If $\Pi$ is **sound** then it is **consistent**: if $x$ is provable it is true, hence $\neg x$ is false and cannot be provable. The converse fails: a consistent system is not guaranteed to be sound.

The bridge to computability is that a system able to contain arithmetic can **describe the computation of a Turing machine**. This lets us replace the notion of truth with a machine searching for proofs.

> [!info] PROPOSITION: NO SYSTEM IS BOTH SOUND AND COMPLETE.
> **Proof idea:** build the machine $P_\Pi$ that, on input $\langle x\rangle$, searches all strings in order of increasing length and accepts if it finds a proof of $x$, rejects if it finds a proof of $\neg x$. If $\Pi$ is sound and complete, a true statement has a proof and a false statement has a proof of its negation, so exactly one of the two searches succeeds: $P_\Pi$ is a **decider** for truth. Then the machine $D(\langle M,y\rangle) = P_\Pi(\langle\varphi_{M,y}\rangle)$, where $\varphi_{M,y}$ is the statement "$M(y)$ halts", would decide $HALT_{TM}$ — impossible.

> [!info] LEMMA: KNOWN COMPUTATIONS ARE PROVABLE.
> If the computation of $M(x)$ has a **computation history whose behaviour is known**, then there is a proof in $\Pi$ describing it.
>
> **Proof idea:** arithmetic can describe the work of a Turing machine, so a proof can emulate the head movements step by step. Note that the behaviour is known not only when $M(x)$ **halts**, but also when it goes into a **voluntary infinite loop**.

> [!info] THEOREM: FIRST INCOMPLETENESS THEOREM.
> If $\Pi$ is a proof system powerful enough to contain arithmetic and $\Pi$ is consistent, then $\Pi$ is incomplete.
>
> **Proof idea:** consider the self-referential statement
> $$\varphi_{P_\Pi} = \text{“} P_\Pi(\langle P_\Pi\rangle) \text{ halts”.}$$
> The machine $P_\Pi$ searches for a proof of $\varphi_{P_\Pi}$ and, if it finds one, enters a **voluntary loop**; it searches for a proof of $\neg\varphi_{P_\Pi}$ and, if it finds one, **halts**. If either statement were provable, the lemma would produce a proof of the other one, making $\Pi$ inconsistent. By consistency, $\varphi_{P_\Pi}$ is therefore **independent**; and since $P_\Pi$ then never finds a proof, it loops forever: $\neg\varphi_{P_\Pi}$ is **true but unprovable**.

**DIAGONAL MACHINE**:

```mermaid
graph TD
    start(( )) --> check["verify that x is a statement"]
    check -->|no| rej(((reject)))
    check -->|yes| k["k = 1"]
    k --> gather["for each ⟨w⟩ with |w| = k"]
    gather --> phi{"VΠ(φ, w) accepts?"}
    phi -->|yes| loop["loop forever"]
    phi -->|no| neg{"VΠ(¬φ, w) accepts?"}
    neg -->|yes| halt(((halt)))
    neg -->|no| next["k = k + 1"]
    next --> gather

    style start fill:none,stroke:none
```

> [!info] THEOREM: SECOND INCOMPLETENESS THEOREM.
> If $\Pi$ is a proof system powerful enough to contain arithmetic and $\Pi$ is consistent, then $\Pi$ cannot prove the statement "$\Pi$ is consistent".
>
> **Proof idea:** formalize inside $\Pi$ the claim of the previous theorem ("if $\varphi$ or $\neg\varphi$ is provable, then $\Pi$ is inconsistent"). Assuming a proof of the consistency of $\Pi$, that formalized claim yields a proof that **neither** $\varphi_{P_\Pi}$ nor $\neg\varphi_{P_\Pi}$ is provable. But by construction of $P_\Pi$, "$\neg\varphi_{P_\Pi}$ is not provable" certifies that $P_\Pi(\langle P_\Pi\rangle)$ runs forever — that is, it is a proof of $\neg\varphi_{P_\Pi}$ itself. This contradicts the unprovability just established.

> [!warning] SKETCH:
> The argument above is the one given in the course notes. The fully rigorous version requires the system to satisfy the **derivability conditions** (the proof predicate must itself be formalizable); we will refine this part with the professor's lecture notes.

> [!info] COROLLARY:
> If $\Pi$ is a proof system powerful enough to contain arithmetic and $\Pi$ is consistent, then $\Pi$ is **incomplete** and cannot prove **its own consistency**. Applied to **ZFC**, this means that we can only assume its consistency from the outside, and that it must leave some true statements unprovable.

###### THEOREMS LINKED:
- [[TEOREMI - CAPITOLO 5#PROPOSITION SOUND AND COMPLETE SYSTEMS - (COURSE NOTES, PAGE 116)|PROPOSITION — SOUND AND COMPLETE]]
- [[TEOREMI - CAPITOLO 5#LEMMA KNOWN COMPUTATIONS ARE PROVABLE - (COURSE NOTES, PAGE 117)|LEMMA — KNOWN COMPUTATIONS]]
- [[TEOREMI - CAPITOLO 5#THEOREM FIRST INCOMPLETENESS THEOREM - (COURSE NOTES, PAGE 118)|FIRST INCOMPLETENESS THEOREM]]
- [[TEOREMI - CAPITOLO 5#THEOREM SECOND INCOMPLETENESS THEOREM - (COURSE NOTES, PAGE 119)|SECOND INCOMPLETENESS THEOREM]]
- [[TEOREMI - CAPITOLO 5#COROLLARY CONSISTENCY, COMPLETENESS AND SELF-CONSISTENCY - (COURSE NOTES, PAGE 119)|COROLLARY — CONSISTENCY]]