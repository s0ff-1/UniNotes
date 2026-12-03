
___
##### THEOREM 5.1 : HALT_TM IS UNDECIDABLE - (PAGE 216)
#THEOREM27

**THESIS**: $HALT_{TM} = \{\langle M,w\rangle \mid M \text{ is a TM and } M \text{ halts on input } w\}$ is undecidable.

**PROOF IDEA**: Assume that a TM $R$ decides $HALT_{TM}$ and use it to construct a TM $S$ that decides $A_{TM}$. Simulating $M$ on $w$ directly is not enough, because the simulation may loop; but if $R$ has already certified that $M$ halts on $w$, the simulation can be run without danger of looping.

**PROOF**: Suppose, for contradiction, that $R$ decides $HALT_{TM}$. Construct
$$S = \text{“On input } \langle M,w\rangle:$$
1. Run $R$ on $\langle M,w\rangle$.
2. If $R$ rejects, reject.
3. If $R$ accepts, simulate $M$ on $w$ until it halts.
4. If $M$ has accepted, accept; if $M$ has rejected, reject.”

$S$ is a decider: if $M$ does not halt on $w$ then $R$ rejects in step 1; otherwise step 3 terminates. Moreover:
- if $M$ accepts $w$, then $R$ accepts and the simulation accepts, so $S$ accepts;
- if $M$ rejects $w$, then $R$ accepts and the simulation rejects, so $S$ rejects.

Hence $S$ decides $A_{TM}$, contradicting Theorem 4.11. Therefore $HALT_{TM}$ is undecidable.

---
##### THEOREM 5.2 : E_TM IS UNDECIDABLE - (PAGE 217)
#THEOREM28

**THESIS**: $E_{TM} = \{\langle M\rangle \mid M \text{ is a TM and } L(M)=\emptyset\}$ is undecidable.

**PROOF IDEA**: Show that $A_{TM} \le_m \overline{E_{TM}}$. Given $\langle M,w\rangle$, modify $M$ so that the resulting machine $M_1$ rejects every string except $w$, and on $w$ behaves as $M$ does. Then $L(M_1)$ is nonempty exactly when $M$ accepts $w$, so testing emptiness of $L(M_1)$ answers the question about $M$ and $w$ — with the answer inverted.

**PROOF**: Suppose, for contradiction, that $R$ decides $E_{TM}$. Construct
$$S = \text{“On input } \langle M,w\rangle:$$
1. Use the description of $M$ and the string $w$ to construct the machine
$$M_1 = \text{“On input } x:$$
2. If $x \neq w$, reject.
3. If $x = w$, run $M$ on $w$ and accept if $M$ accepts.”
4. Run $R$ on $\langle M_1\rangle$.
5. If $R$ accepts, reject; if $R$ rejects, accept.”

The description of $M_1$ is computable from $M$ and $w$: it suffices to add to $M$ some states that compare the input with $w$ symbol by symbol. Now:
- if $M$ accepts $w$, then $L(M_1) = \{w\} \neq \emptyset$, so $R$ rejects $\langle M_1\rangle$ and $S$ accepts $\langle M,w\rangle$;
- if $M$ does not accept $w$, then $L(M_1) = \emptyset$, so $R$ accepts $\langle M_1\rangle$ and $S$ rejects $\langle M,w\rangle$.

Thus $S$ decides $A_{TM}$, contradicting Theorem 4.11. Therefore $E_{TM}$ is undecidable.

---
##### THEOREM 5.4 : EQ_TM IS UNDECIDABLE - (PAGE 220)
#THEOREM29

**THESIS**: $EQ_{TM} = \{\langle M_1,M_2\rangle \mid M_1,M_2 \text{ are TMs and } L(M_1)=L(M_2)\}$ is undecidable.

**PROOF IDEA**: Show that $E_{TM} \le_m EQ_{TM}$. Emptiness is the special case of equivalence in which one of the two languages is fixed to $\emptyset$: it suffices to compare $M$ with a machine that rejects every input, so a decider for $EQ_{TM}$ would decide $E_{TM}$.

**PROOF**: Suppose, for contradiction, that $R$ decides $EQ_{TM}$. Construct
$$S = \text{“On input } \langle M\rangle:$$
1. Run $R$ on input $\langle M,M_1\rangle$, where $M_1$ is a TM that rejects all inputs.
2. If $R$ accepts, accept; if $R$ rejects, reject.”

Since $L(M_1) = \emptyset$, we have $L(M) = L(M_1)$ exactly when $L(M) = \emptyset$. Hence $S$ decides $E_{TM}$. But $E_{TM}$ is undecidable by Theorem 5.2, a contradiction. Therefore $EQ_{TM}$ is undecidable.

---
##### THEOREM 5.22 : REDUCTIONS PRESERVE DECIDABILITY - (PAGE 236)
#THEOREM30

**THESIS**: If $A \le_m B$ and $B$ is decidable, then $A$ is decidable.

**PROOF**: Let $M$ be a decider for $B$ and let $f$ be the reduction from $A$ to $B$, computed by a TM $F$. Construct
$$N = \text{“On input } w:$$
1. Compute $f(w)$.
2. Run $M$ on input $f(w)$ and output whatever $M$ outputs.”

If $w \in A$, then $f(w) \in B$ because $f$ is a reduction from $A$ to $B$, so $M$ accepts $f(w)$ and $N$ accepts $w$. If $w \notin A$, then $f(w) \notin B$, so $M$ rejects $f(w)$ and $N$ rejects $w$. Therefore $N$ decides $A$.

---
##### COROLLARY 5.23 : REDUCTIONS PRESERVE UNDECIDABILITY - (PAGE 236)
#COROLLARY5

**THESIS**: If $A \le_m B$ and $A$ is undecidable, then $B$ is undecidable.

**PROOF**: Contrapositive of Theorem 5.22. If $B$ were decidable, then $A$ would be decidable as well, contradicting the hypothesis.

---
##### THEOREM 5.28 : REDUCTIONS PRESERVE RECOGNIZABILITY - (PAGE 237)
#THEOREM31

**THESIS**: If $A \le_m B$ and $B$ is Turing-recognizable, then $A$ is Turing-recognizable.

**PROOF**: The proof is the same as that of Theorem 5.22, with recognizers in place of deciders. Let $M$ be a recognizer for $B$ and $f$ the reduction from $A$ to $B$. Construct
$$N = \text{“On input } w:$$
1. Compute $f(w)$.
2. Run $M$ on input $f(w)$ and output whatever $M$ outputs.”

If $w \in A$, then $f(w) \in B$, so $M$ accepts $f(w)$ and $N$ accepts $w$. Nothing is required when $w \notin A$: in that case $N$ may reject or loop, which is allowed for a recognizer.

---
##### COROLLARY 5.29 : REDUCTIONS PRESERVE NON-RECOGNIZABILITY - (PAGE 238)
#COROLLARY6

**THESIS**: If $A \le_m B$ and $A$ is not Turing-recognizable, then $B$ is not Turing-recognizable.

**PROOF**: Contrapositive of Theorem 5.28. If $B$ were Turing-recognizable, then $A$ would be Turing-recognizable too, contradicting the hypothesis.

---
##### THEOREM 5.30 : EQ_TM IS NEITHER RECOGNIZABLE NOR CO-RECOGNIZABLE - (PAGE 238)
#THEOREM32

**THESIS**: $EQ_{TM}$ is neither Turing-recognizable nor co-Turing-recognizable.

**PROOF IDEA**: Two reductions from $A_{TM}$ whose only difference is the first of the two machines. The first one, with $M_1$ that always rejects, reduces $A_{TM}$ to $\overline{EQ_{TM}}$ and proves that $EQ_{TM}$ is not recognizable. The second one, with $M_1$ that always accepts, reduces $A_{TM}$ to $EQ_{TM}$ and proves that $\overline{EQ_{TM}}$ is not recognizable.

**PROOF**: First we show that $EQ_{TM}$ is not Turing-recognizable, by showing $A_{TM} \le_m \overline{EQ_{TM}}$. Let $F$ be
$$F = \text{“On input } \langle M,w\rangle:$$
1. Construct the following two machines, $M_1$ and $M_2$.
$$M_1 = \text{“On any input:}$$
2. Reject.”
$$M_2 = \text{“On any input:}$$
3. Run $M$ on $w$. If it accepts, accept.”
4. Output $\langle M_1,M_2\rangle$.”

Here $M_1$ accepts nothing. If $M$ accepts $w$, then $M_2$ accepts everything, so $L(M_1) = \emptyset \neq \Sigma^* = L(M_2)$ and $\langle M_1,M_2\rangle \in \overline{EQ_{TM}}$. Conversely, if $M$ does not accept $w$, then $M_2$ accepts nothing, so $L(M_1) = L(M_2) = \emptyset$ and $\langle M_1,M_2\rangle \in EQ_{TM}$. Hence $f$ computed by $F$ reduces $A_{TM}$ to $\overline{EQ_{TM}}$.

By the observation that $A \le_m B$ iff $\overline{A} \le_m \overline{B}$, this means $\overline{A_{TM}} \le_m EQ_{TM}$. Since $\overline{A_{TM}}$ is not Turing-recognizable (Corollary 4.23), Corollary 5.29 implies that $EQ_{TM}$ is not Turing-recognizable.

Now we show that $EQ_{TM}$ is not co-Turing-recognizable, by showing $A_{TM} \le_m EQ_{TM}$. Let $G$ be
$$G = \text{“On input } \langle M,w\rangle:$$
1. Construct the following two machines, $M_1$ and $M_2$.
$$M_1 = \text{“On any input:}$$
2. Accept.”
$$M_2 = \text{“On any input:}$$
3. Run $M$ on $w$.
4. If it accepts, accept.”
5. Output $\langle M_1,M_2\rangle$.”

The only difference from $F$ is in $M_1$, which now accepts every input. If $M$ accepts $w$, then $M_2$ accepts everything, so $L(M_1) = L(M_2) = \Sigma^*$ and $\langle M_1,M_2\rangle \in EQ_{TM}$. If $M$ does not accept $w$, then $L(M_2) = \emptyset \neq \Sigma^* = L(M_1)$ and $\langle M_1,M_2\rangle \notin EQ_{TM}$. Hence $g$ computed by $G$ reduces $A_{TM}$ to $EQ_{TM}$, i.e. $\overline{A_{TM}} \le_m \overline{EQ_{TM}}$. Since $\overline{A_{TM}}$ is not Turing-recognizable, Corollary 5.29 implies that $\overline{EQ_{TM}}$ is not Turing-recognizable, that is, $EQ_{TM}$ is not co-Turing-recognizable.

Therefore $EQ_{TM}$ is neither Turing-recognizable nor co-Turing-recognizable.

---
##### PROPOSITION : VALID AND COMPLETE SYSTEMS - (COURSE NOTES, PAGE 116)
#PROPOSITION1

**THESIS**: Let $\Pi$ be a proof system powerful enough to contain arithmetic. Then $\Pi$ cannot be both **valid** and **complete**.

**PROOF**: Define
$$R_\Pi = \text{“On input } \langle x\rangle:$$
1. For every $k = 1,2,3,\dots$:
2. For every $\pi \in \Sigma^*$ with $|\pi| = k$:
3. If $V_\Pi(\langle x,\pi\rangle)$ accepts, accept.
4. If $V_\Pi(\langle\neg x,\pi\rangle)$ accepts, reject.”

Assume that $\Pi$ is valid and complete.
- **Termination.** For every statement $x$, by the principle of excluded middle at least one of $x$ and $\neg x$ is true; by completeness at least one of them is provable; the search therefore finds a proof and $R_\Pi$ halts.
- **Correctness.** If $R_\Pi$ accepts, it has found a proof of $x$, so $x$ is true by validity. If $R_\Pi$ rejects, it has found a proof of $\neg x$, so $\neg x$ is true by validity, i.e. $x$ is false.

Hence $R_\Pi$ is a decider and
$$L(R_\Pi) = \{\langle x\rangle \mid x \text{ is true}\}.$$
Now let $M$ be a TM and $w \in \Sigma^*$, and consider the statement
$$\varphi_{M,w} = \text{“}M(w) \neq \infty\text{”}$$
("$M$ halts on $w$"), which $\Pi$ can express because it contains arithmetic. Define $D(\langle M,w\rangle) = R_\Pi(\langle\varphi_{M,w}\rangle)$. Since $R_\Pi$ is a decider, so is $D$, and $L(D) = HALT_{TM}$. But $HALT_{TM}$ is undecidable (Theorem 5.1), a contradiction. Hence $\Pi$ cannot be both valid and complete.

---
##### LEMMA : EXECUTION TRACES ARE PROVABLE - (COURSE NOTES, PAGE 117)
#LEMMA6

**THESIS**: Let $\Pi$ be a proof system powerful enough to contain arithmetic, $M$ a TM and $w \in \Sigma^*$. If the computation of $M$ on $w$ has an execution trace of $t \ge 1$ steps, then there is a proof in $\Pi$ of the statement describing it. In particular, if $M(w)$ halts, then "$\varphi_{M,w} = \text{“}M(w)\neq\infty\text{”}$" is provable in $\Pi$.

**PROOF**: Since $\Pi$ contains arithmetic, it can encode configurations of $M$ as strings. Let $C_0$ be the initial configuration and $C_t$ the configuration reached after $t$ steps. The statement
$$C_0 \text{ is the initial configuration} \;\wedge\; C_{i+1} \text{ follows from } C_i \text{ for } i = 0,\dots,t-1$$
is expressible in arithmetic, and each of the $t$ transitions is justified by applying the rules of $\Pi$. Their repeated application yields a proof in $\Pi$ that emulates the head movements step by step and describes the trace up to $C_t$.

**NOTE**: a **voluntary infinite loop** is a syntactic property of the machine: the description of $M$ itself shows that it will never halt, so the statement "$M(w)=\infty$" is also provable, even though no finite trace contains the whole computation.

---
##### THEOREM : FIRST INCOMPLETENESS THEOREM - (COURSE NOTES, PAGE 118)
#THEOREM33

**THESIS**: Let $\Pi$ be a proof system powerful enough to contain arithmetic. If $\Pi$ is consistent, then $\Pi$ is incomplete, i.e. there exists a statement independent of $\Pi$.

**PROOF**: Define
$$D = \text{“On input } \langle M\rangle:$$
1. For every $k = 1,2,3,\dots$:
2. For every $\pi \in \Sigma^*$ with $|\pi| = k$:
3. If $\pi$ proves “$M(\langle M\rangle) \neq \infty$”, enter a voluntary loop.
4. If $\pi$ proves “$M(\langle M\rangle) = \infty$”, halt.”

**Claim.** If “$D(\langle D\rangle) \neq \infty$” or “$D(\langle D\rangle) = \infty$” is provable, then $\Pi$ is inconsistent.

- Suppose “$D(\langle D\rangle) = \infty$” is provable. Then $D$ finds such a proof and, by step 4, **halts** on input $\langle D\rangle$. Its execution trace is finite, so by Lemma 6 there is a proof of “$D(\langle D\rangle) \neq \infty$”. Hence both statements are provable.
- Suppose “$D(\langle D\rangle) \neq \infty$” is provable. Then $D$ finds such a proof and, by step 3, **loops forever** on input $\langle D\rangle$. This is a voluntary loop, so by Lemma 6 there is a proof of “$D(\langle D\rangle) = \infty$”. Again both statements are provable.

Assume now that $\Pi$ is consistent. By the contrapositive of the claim, neither “$D(\langle D\rangle) \neq \infty$” nor “$D(\langle D\rangle) = \infty$” is provable in $\Pi$. In particular, on input $\langle D\rangle$ the machine $D$ never finds a proof and therefore loops forever, so **“$D(\langle D\rangle) = \infty$” is true**, and it is the independent statement. Hence $\Pi$ is incomplete.

---
##### THEOREM : SECOND INCOMPLETENESS THEOREM - (COURSE NOTES, PAGE 119)
#THEOREM34

**THESIS**: Let $\Pi$ be a proof system powerful enough to contain arithmetic. If $\Pi$ is consistent, then $\Pi$ cannot prove the statement "$\Pi$ is consistent".

**PROOF**: Let $D$ be the diagonal machine of the first incompleteness theorem and let
$$\psi = \text{“}D(\langle D\rangle) = \infty\text{”.}$$
Assuming that $\Pi$ is consistent, the argument of the first theorem establishes:
1. $\psi$ is **true**: $D$ never finds a proof and loops forever;
2. neither $\psi$ nor $\neg\psi$ is provable in $\Pi$.

Since $\Pi$ contains arithmetic, the implication
$$\text{“}\Pi \text{ is consistent”} \implies \psi$$
is itself **provable in** $\Pi$: it is the formalization of point 1. Suppose now, for contradiction, that "$\Pi$ is consistent" is provable in $\Pi$. Then by modus ponens $\psi$ would be provable in $\Pi$, contradicting point 2. Therefore "$\Pi$ is consistent" is not provable in $\Pi$.

**NOTE**: the step that must be justified is the formalization of the implication inside $\Pi$ (the derivability conditions).

---
##### COROLLARY : CONSISTENCY, COMPLETENESS AND SELF-CONSISTENCY - (COURSE NOTES, PAGE 119)
#COROLLARY7

**THESIS**: Let $\Pi$ be a proof system powerful enough to contain arithmetic. If $\Pi$ is consistent, then $\Pi$ is not complete and cannot prove its own consistency.

**PROOF**: The first part is the first incompleteness theorem, the second part is the second incompleteness theorem. In particular, for **ZFC** and for **Peano arithmetic** we can only assume consistency from the outside, and by the first theorem they must be incomplete.

---