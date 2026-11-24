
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