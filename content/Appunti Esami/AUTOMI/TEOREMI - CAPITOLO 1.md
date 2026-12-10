___

##### THEOREM 1.25 : CLOSURE OF THE UNION OPERATION - (PAGE 45)
#THEOREM1

**THESIS**: The class of regular languages is closed under union: if $A_1,A_2$ are regular, so is $A_1\cup A_2$.

**PROOF IDEA**: Simulate $M_1$ and $M_2$ at the same time; a state of the new machine is a **pair** of states.

**PROOF**:
Let $M_1=(Q_1,\Sigma,\delta_1,q_1,F_1)$ and $M_2=(Q_2,\Sigma,\delta_2,q_2,F_2)$ be DFAs recognizing $A_1$ and $A_2$. Construct $M=(Q,\Sigma,\delta,q_0,F)$:
1. $Q=Q_1\times Q_2$.
2. $\delta((r_1,r_2),a)=(\delta_1(r_1,a),\delta_2(r_2,a))$.
3. $q_0=(q_1,q_2)$.
4. $F=\{(r_1,r_2)\mid r_1\in F_1 \ \lor\ r_2\in F_2\}=(F_1\times Q_2)\cup(Q_1\times F_2)$.

**Correctness.** By induction on $|w|$,
$$\hat\delta((q_1,q_2),w)=\bigl(\hat\delta_1(q_1,w),\hat\delta_2(q_2,w)\bigr).$$
Therefore
$$w\in L(M)\iff \hat\delta((q_1,q_2),w)\in F\iff \hat\delta_1(q_1,w)\in F_1 \ \lor\ \hat\delta_2(q_2,w)\in F_2\iff w\in A_1\cup A_2.$$
Hence $L(M)=A_1\cup A_2$. $\blacksquare$

---

##### THEOREM 1.26 : CLOSURE OF THE CONCATENATION - (PAGE 47)
#THEOREM2

**THESIS**: The class of regular languages is closed under concatenation: if $A_1,A_2$ are regular, so is $A_1\circ A_2$.

**PROOF IDEA**: A DFA cannot guess where the first string ends; nondeterminism solves this. From every accept state of $N_1$ add an $\varepsilon$-arrow into the start state of $N_2$; the accept states are those of $N_2$.

**PROOF**: Let $N_1=(Q_1,\Sigma,\delta_1,q_1,F_1)$ and $N_2=(Q_2,\Sigma,\delta_2,q_2,F_2)$ recognize $A_1$ and $A_2$, with $Q_1\cap Q_2=\emptyset$. Construct $N=(Q,\Sigma,\delta,q_1,F_2)$:
1. $Q=Q_1\cup Q_2$.
2. The start state is $q_1$.
3. The accept states are those of $N_2$.
4. For $q\in Q$ and $a\in\Sigma_\varepsilon$,
$$\delta(q,a)=
\begin{cases}
\delta_1(q,a) & q\in Q_1\setminus F_1,\\
\delta_1(q,a) & q\in F_1,\ a\neq\varepsilon,\\
\delta_1(q,\varepsilon)\cup\{q_2\} & q\in F_1,\ a=\varepsilon,\\
\delta_2(q,a) & q\in Q_2.
\end{cases}$$

**Correctness.** If $w=xy$ with $x\in A_1$, $y\in A_2$, $N$ reads $x$ inside $N_1$, reaches $F_1$, follows the $\varepsilon$-arrow to $q_2$ and reads $y$ inside $N_2$, ending in $F_2$. Conversely, every accepting run crosses from $Q_1$ to $Q_2$ only through the new $\varepsilon$-arrows (and must end in $Q_2$, since $F=F_2$); splitting $w$ at the first such crossing gives $w=xy$ with $x$ accepted by $N_1$ and $y$ by $N_2$. Hence $L(N)=A_1\circ A_2$. $\blacksquare$


---
##### THEOREM 1.39 : EQUIVALENCE OF NFAs AND DFAs - (PAGE 55)
#THEOREM3

**THESIS**: Every NFA has an **equivalent** DFA.

**PROOF IDEA**: The DFA simulates the NFA and, in each of its states, remembers the **set of states** in which the NFA could be after reading the input so far. Since $Q$ has $k$ states, the DFA has at most $2^k$ states.

**PROOF**:
Let $N=(Q,\Sigma,\delta,q_0,F)$ be the NFA recognizing a language $A$, with $\delta: Q\times\Sigma_\varepsilon\to\mathcal{P}(Q)$. We construct a DFA $M=(Q',\Sigma,\delta',q'_0,F')$ recognizing $A$.

**Case 1 — $N$ has no $\varepsilon$-arrows.**
1. $Q'=\mathcal{P}(Q)$: every state of $M$ is a set of states of $N$.
2. $q'_0=\{q_0\}$.
3. $F'=\{R\in Q' \mid R\cap F\neq\emptyset\}$.
4. For $R\in Q'$ and $a\in\Sigma$,
$$\delta'(R,a)=\bigcup_{r\in R}\delta(r,a).$$

**Case 2 — $N$ has $\varepsilon$-arrows.**
For $R\subseteq Q$ define
$$E(R)=\{\,q\in Q \mid q \text{ can be reached from some } r\in R \text{ by } 0 \text{ or more } \varepsilon\text{-arrows}\,\}.$$
Then $R\subseteq E(R)$, and only two points change:
1. $q'_0=E(\{q_0\})$;
2. for $R\in Q'$ and $a\in\Sigma$,
$$\delta'(R,a)=\bigcup_{r\in R}E\bigl(\delta(r,a)\bigr).$$

This concludes the construction. $\blacksquare$

###### EXAMPLE — FROM AN NFA WITH $\varepsilon$-ARROWS TO ITS DFA

Let $N$ have states $q_1,q_2,q_3$, start $q_1$, $F=\{q_3\}$ and transitions
$$\varepsilon: q_1\to q_2, \qquad a: q_2\to q_2, \qquad b: q_2\to q_3.$$

```mermaid
graph LR
    start(( )) --> q1((q1))
    q1 -->|"ε"| q2((q2))
    q2 -->|"a"| q2
    q2 -->|"b"| q3(((q3)))

    style start fill:none,stroke:none
```

Then $E(\{q_1\})=\{q_1,q_2\}$, so $q'_0=\{q_1,q_2\}$, and $F'=\{R \mid q_3\in R\}$. The transition table of $M$ is:

| $R$ | $a$ | $b$ |
|---|---|---|
| $\{q_1,q_2\}$ | $\{q_2\}$ | $\{q_3\}$ |
| $\{q_2\}$ | $\{q_2\}$ | $\{q_3\}$ |
| $\{q_3\}$ | $\emptyset$ | $\emptyset$ |
| $\emptyset$ | $\emptyset$ | $\emptyset$ |

For instance $\delta'(\{q_1,q_2\},b)=E(\delta(q_1,b)\cup\delta(q_2,b))=E(\emptyset\cup\{q_3\})=\{q_3\}$. The reachable states are $\{q_1,q_2\},\{q_2\},\{q_3\},\emptyset$, and $M$ accepts $a^*b$, exactly as $N$.

---

###### ADDITIONAL — WHY THE CONSTRUCTION WORKS

> [!info] NOT IN THE LECTURE
> The lecture ends after the construction. This appendix adds the correctness argument and covers Case 1 as the special case $E(R)=R$.

**CLAIM**: For every $w\in\Sigma^*$,
$$\hat\delta'(q'_0,w)=\{\,q\in Q \mid \text{there is a path in } N \text{ from } q_0 \text{ to } q \text{ labelled } w\,\},$$
where paths may contain $\varepsilon$-arrows anywhere.

**PROOF (induction on $|w|$)**:
- *Base* ($w=\varepsilon$): $\hat\delta'(q'_0,\varepsilon)=q'_0=E(\{q_0\})$, exactly the states reachable from $q_0$ by a path labelled $\varepsilon$.
- *Step* ($w=va$, $a\in\Sigma$):
$$\hat\delta'(q'_0,va)=\delta'(\hat\delta'(q'_0,v),a)=E\!\left(\bigcup_{r\in\hat\delta'(q'_0,v)}\delta(r,a)\right).$$
By the induction hypothesis $\hat\delta'(q'_0,v)$ is the set of states reachable after $v$; the sets $\delta(r,a)$ are those reachable after reading $a$; $E$ closes with respect to $\varepsilon$. Hence the result is exactly the set of states reachable by a path labelled $va$. $\square$

**CONCLUSION**:
$$w\in L(N)\iff \hat\delta'(q'_0,w)\cap F\neq\emptyset\iff \hat\delta'(q'_0,w)\in F'\iff w\in L(M),$$
therefore $L(M)=L(N)$. $\blacksquare$

---

##### T##### THEOREM 1.45: CLOSURE UNDER UNION - (PAGE 59)
#THEOREM4

**THESIS**: The class of regular languages is closed under the **union operation**.

**PROOF IDEA**: Instead of proceeding with the Cartesian product we take two NFAs, $N_1$ and $N_2$, and combine them into one new NFA, $N$. The new machine starts in a fresh state $q_0$ and uses **nondeterminism** to choose, with an $\varepsilon$-arrow, which of the two machines to simulate.

```mermaid
graph LR
    q0((q0)) -->|ε| q1((q1))
    q0 -->|ε| q2((q2))
    
    subgraph N1
        q1 -.-> f1(((f1)))
    end
    
    subgraph N2
        q2 -.-> f2(((f2)))
    end
```

**PROOF**:
Let $N_1 = (Q_1, \Sigma_1, \delta_1, q_1, F_1)$ recognize $A_1$, and
$N_2 = (Q_2, \Sigma_2, \delta_2, q_2, F_2)$ recognize $A_2$. Assume $Q_1\cap Q_2=\emptyset$ (otherwise rename the states) and let $\Sigma=\Sigma_1\cup\Sigma_2$, extending $\delta_1,\delta_2$ so that they return $\emptyset$ on symbols outside their alphabet.

Construct $N = (Q, \Sigma, \delta, q_0, F)$ to recognize $A_1 \cup A_2$:

1. $Q = \{q_0\} \cup Q_1 \cup Q_2$.
2. $q_0$ is the start state of $N$.
3. $F = F_1 \cup F_2$.
4. For every $q\in Q$ and $a\in\Sigma_\varepsilon$,
$$\delta(q, a) =
\begin{cases} 
\delta_1(q, a) & q \in Q_1, \\ 
\delta_2(q, a) & q \in Q_2, \\ 
\{q_1, q_2\} & q = q_0 \text{ and } a = \varepsilon, \\ 
\emptyset & q = q_0 \text{ and } a \neq \varepsilon.
\end{cases}$$

>[!info] **Correctness.**
($\supseteq$) If $w\in A_1$, the run that starts with the $\varepsilon$-arrow $q_0\to q_1$ and then follows an accepting run of $N_1$ on $w$ accepts; analogously, if $w\in A_2$ the run that starts with $q_0\to q_2$ accepts. Hence $A_1\cup A_2\subseteq L(N)$.
($\subseteq$) Every accepting run of $N$ leaves $q_0$ through one of the two $\varepsilon$-arrows, because for $a\neq\varepsilon$ we have $\delta(q_0,a)=\emptyset$. After that move it can never return to $q_0$ nor pass to the other machine, since there are no transitions between $Q_1$ and $Q_2$. Therefore the run is entirely an accepting run of $N_1$ or entirely an accepting run of $N_2$, so $w\in A_1\cup A_2$.

Hence $L(N)=A_1\cup A_2$, and the class of regular languages is closed under union. $\blacksquare$

---

##### THEOREM 1.47: CLOSURE UNDER CONCATENATION - (PAGE 60)
#THEOREM5

**THESIS**: The class of regular languages is closed under the **concatenation operation**.

**PROOF IDEA**: For this case we follow what was done for the union but with some exceptions. We assign $N$'s start to be the same as $N_1$ and transform the accept states of $N_1$ by adding $\varepsilon$-arrows that nondeterministically allow branching to $N_2$.

```mermaid
graph LR
    subgraph N1
        q1((q1)) -.-> f1((f1))
    end
    
    f1 -->|ε| q2((q2))
    
    subgraph N2
        q2 -.-> f2(((f2)))
    end
```

**PROOF**:
Let $N_1 = (Q_1, \Sigma_1, \delta_1, q_1, F_1)$ recognize $A_1$, and
$N_2 = (Q_2, \Sigma_2, \delta_2, q_2, F_2)$ recognize $A_2$. Assume $Q_1\cap Q_2=\emptyset$ (rename the states if needed) and let $\Sigma=\Sigma_1\cup\Sigma_2$, extending $\delta_1,\delta_2$ with $\emptyset$ outside their alphabet.

Construct $N = (Q, \Sigma, \delta, q_1, F_2)$ to recognize $A_1 \circ A_2$:

1. $Q = Q_1 \cup Q_2$.
2. $q_1$ is the same as the start state of $N_1$.
3. $F_2$ are the same accept states as the ones of $N_2$.
4. For every $q\in Q$ and $a\in\Sigma_\varepsilon$,
$$\delta(q, a) =
\begin{cases} 
\delta_1(q, a) & q \in Q_1 \text{ and } q \notin F_1, \\ 
\delta_1(q, a) & q \in F_1 \text{ and } a \neq \varepsilon, \\ 
\delta_1(q, a) \cup \{q_2\} & q \in F_1 \text{ and } a = \varepsilon, \\ 
\delta_2(q, a) & q \in Q_2.
\end{cases}$$

>[!info] **Correctness.**
($\supseteq$) If $w=xy$ with $x\in A_1$ and $y\in A_2$, $N$ follows an accepting run of $N_1$ on $x$, reaches a state of $F_1$, takes the $\varepsilon$-arrow to $q_2$ and then follows an accepting run of $N_2$ on $y$, ending in $F_2$. Hence $A_1\circ A_2\subseteq L(N)$.
($\subseteq$) Let $r$ be an accepting run of $N$ on $w$. Since $F=F_2$ and $Q_1,Q_2$ are disjoint, the run must end in $Q_2$; the only edges from $Q_1$ to $Q_2$ are the new $\varepsilon$-arrows out of $F_1$, so the run crosses exactly once. Splitting $w$ at that crossing gives $w=xy$, where $x$ is read inside $N_1$ by a run ending in $F_1$ and $y$ is read inside $N_2$ by a run ending in $F_2$. Hence $x\in A_1$, $y\in A_2$ and $w\in A_1\circ A_2$.

Therefore $L(N)=A_1\circ A_2$. $\blacksquare$

---

##### THEOREM 1.49: CLOSURE UNDER STAR - (PAGE 62)
#THEOREM6

**THESIS**: The class of regular languages is closed under the **star operation**.

**PROOF IDEA**: We take an NFA $N_1$ for $A_1$ and modify it to recognize $A^*_1$: the resulting $N$ is like $N_1$ with additional $\varepsilon$-arrows returning to the start state from the accept states, so that when the machine arrives at the end of a valid piece it can jump back and read the next one. A new start state, which is also accepting, handles $\varepsilon$.

```mermaid
graph LR
    q0(((q0))) -->|ε| q1((q1))
    
    subgraph N1
        q1 -.-> f1(((f1)))
    end
    
    f1 -->|ε| q1
```

**PROOF**:
Let $N_1 = (Q_1, \Sigma_1, \delta_1, q_1, F_1)$ recognize $A_1$, with $\Sigma=\Sigma_1$ and $q_0\notin Q_1$. Construct $N = (Q, \Sigma, \delta, q_0, F)$ to recognize $A^*_1$:

1. $Q = \{q_0\} \cup Q_1$.
2. $q_0$ is the new start state.
3. $F = \{q_0\} \cup F_1$.
4. For every $q\in Q$ and $a\in\Sigma_\varepsilon$,
$$\delta(q, a) =
\begin{cases} 
\delta_1(q, a) & q \in Q_1 \text{ and } q \notin F_1, \\ 
\delta_1(q, a) & q \in F_1 \text{ and } a \neq \varepsilon, \\ 
\delta_1(q, a) \cup \{q_1\} & q \in F_1 \text{ and } a = \varepsilon, \\ 
\{q_1\} & q = q_0 \text{ and } a = \varepsilon, \\ 
\emptyset & q = q_0 \text{ and } a \neq \varepsilon.
\end{cases}$$

>[!info] **Correctness.**
($\supseteq$) By induction on $k$. For $k=0$, $\varepsilon\in L(N)$ because $q_0\in F$. For $k\ge 1$, let $w=w_1\cdots w_k$ with each $w_i\in A_1$: $N$ takes the $\varepsilon$-arrow $q_0\to q_1$, follows an accepting run of $N_1$ on $w_1$, takes the $\varepsilon$-arrow from $F_1$ back to $q_1$, and repeats for $w_2,\dots,w_k$; the last factor ends in $F_1\subseteq F$. Hence $A_1^*\subseteq L(N)$.
($\subseteq$) Let $r$ be an accepting run of $N$ on $w$. If $w=\varepsilon$ there is nothing to prove. Otherwise the first move is $q_0\to q_1$ (for $a\neq\varepsilon$, $\delta(q_0,a)=\emptyset$). Cut the run every time it takes an $\varepsilon$-arrow from a state of $F_1$ back to $q_1$. Between two consecutive cuts the run goes from $q_1$ to a state of $F_1$ without leaving $Q_1$, so it is an accepting run of $N_1$; the final segment ends in $F_1$ for the same reason, because no edge leads back to $q_0$. Hence $w$ is a concatenation of strings of $A_1$, so $w\in A_1^*$.

Therefore $L(N)=A_1^*$. $\blacksquare$

---

##### THEOREM 1.54: REGULAR EXPRESSION - (PAGE 66)
#THEOREM7 #LEMMA1

**THESIS**: A language is regular if and only if some regular expression describes it.

**NOTE**: the theorem has two directions. This block proves the first one (regular expression → NFA); the second one (NFA → regular expression) is Lemma 1.60 below.

**LEMMA**: If a language is described by a regular expression, then it is regular.

**PROOF IDEA**: Given a regular expression $R$ describing $L$, we convert $R$ into an NFA $N$ recognizing $L$. **Since a language recognized by an NFA is regular, this proves the lemma**.

**PROOF**:
We proceed by **structural induction** on the regular expression $R$, considering the six cases of its definition.

**Base cases.**

1. $R=a$ for some $a\in\Sigma$: $L(R)=\{a\}$ and
$$N=(\{q_1,q_2\},\Sigma,\delta,q_1,\{q_2\})$$
with $\delta(q_1,a)=q_2$ and $\delta(r,b)=\emptyset$ for every other pair $(r,b)$. Then $L(N)=\{a\}=L(R)$.

```mermaid
graph LR
    start(( )) --> q1((q1))
    q1 -->|a| q2(((q2)))
    
    style start fill:none,stroke:none
```

2. $R=\varepsilon$: $L(R)=\{\varepsilon\}$ and
$$N=(\{q_1\},\Sigma,\delta,q_1,\{q_1\})$$
with $\delta(q,a)=\emptyset$ for every $(q,a)$. Then $L(N)=\{\varepsilon\}=L(R)$.

```mermaid
graph LR
    start(( )) --> q1(((q1)))
    
    style start fill:none,stroke:none
```

3. $R=\emptyset$: $L(R)=\emptyset$ and
$$N=(\{q\},\Sigma,\delta,q,\emptyset)$$
with $\delta(q,a)=\emptyset$ for every $a$. Then $L(N)=\emptyset=L(R)$.

```mermaid
graph LR
    start(( )) --> q((q))
    
    style start fill:none,stroke:none
```

**Inductive step.** Let $R_1,R_2$ be regular expressions and assume, as inductive hypothesis, that there exist NFAs $N_1,N_2$ with
$$L(N_1)=L(R_1) \qquad\text{and}\qquad L(N_2)=L(R_2).$$

4. $R=R_1\cup R_2$: by the construction of Theorem 1.45 there is an NFA $N$ with
$$L(N)=L(N_1)\cup L(N_2)=L(R_1)\cup L(R_2)=L(R).$$
5. $R=R_1\circ R_2$: by the construction of Theorem 1.47 there is an NFA $N$ with
$$L(N)=L(N_1)\circ L(N_2)=L(R_1)\circ L(R_2)=L(R).$$
6. $R=R_1^\ast$: by the construction of Theorem 1.49 there is an NFA $N$ with
$$L(N)=L(N_1)^\ast=L(R_1)^\ast=L(R).$$

In every case $L(R)$ is recognized by an NFA. By structural induction, every language described by a regular expression is regular. $\square$

---

##### LEMMA 1.60: OTHER DIRECTION OF 1.54 - (PAGE 69)
#LEMMA2

**LEMMA**: If a language is regular, then it is described by a regular expression.

**PROOF IDEA**: We need to show that if a language A is regular, a regular
expression describes it. So we will convert a DFA into equivalent regular expressions. The conversion is divided in two steps, the first we convert the DFA into a GNFA and then for the second step we convert the GNFA into a regular expression.

>[!info] For convenience is required to use a GNFA in a special form thatt meets some conditions:
> - The start state has transition arrows going to every other state but no arrows coming in from any other state.
>
> - There is only a single accept state, and it has arrows coming in from every other state but no arrows going to any other state. Furthermore, the accept state is not the same as the start state.
>
> - Except for the start and accept states, one arrow goes from every state to every other state and also from each state to itself.

We can easily convert a DFA into a GNFA in the special form. We simply add a new start state with an ε arrow to the old start state and a new accept state with ε arrows from the old accept states. If any arrows have multiple labels (or if there are multiple arrows going between the same two states in the same direction), we replace each with a single arrow whose label is the union of the previous labels.

###### COMPLETE TRANSITION GRAPH AND GNFA TO REGULAR:
```mermaid
graph LR
    A[3-state DFA] --> B[5-state GNFA]
    B --> C[4-state GNFA]
    C --> D[3-state GNFA]
    D --> E[2-state GNFA]
    E --> F((regular expression))
```


**Before:**

```mermaid
graph LR
    qi((qi)) -->|R1| qrip((qrip))
    qrip -->|R2| qrip
    qrip -->|R3| qj((qj))
    qi -->|R4| qj
```

**After**:

```mermaid
graph LR
    qi((qi)) -->|"(R1)(R2)*(R3) U (R4)"| qj((qj))
```


**PROOF**:
Let $M$ be a DFA for language $A$. Then we convert it to a GNFA adding a new start state, accept state and if necessary new $\varepsilon$ arrows. We use the procedure CONVERT($G$), which takes a GNFA and returns an equivalent regular expression using **recursion**.

**CONVERT($G$)**:

1. Let $k$ be the number of stets of $G$.
2. If $k = 2$, then $G$ must have only two states. It returns the REG expression $R$.
3. If $K > 2$, we select any state $q_{rip} \in Q$ different from $q_{start}$ and $q_{accept}$ and let $G'$ be GNFA $(Q', \Sigma, \delta', q_{start}, q_{accept})$, where $Q' = Q - \{q_{rip}\}$. For any $q_i \in Q' - \{q_{accept}\}$ and any $q_j \in Q' - \{q_{start}\}$, the new transition function is:

$$\delta'(q_i, q_j) = (R_1)(R_2)^*(R_3) \cup (R_4)$$

	with $R_1 = \delta(q_i, q_{rip})$, $R_2 = \delta(q_{rip}, q_{rip})$, $R_3 = \delta(q_{rip}, q_j)$ and $R_4 = \delta(q_i, q_j)$.

4. Compute CONVERT($G'$) and return its value.

---
##### CLAIM 1.65 - (PAGE 74)
#CLAIM3

**CLAIM**: For every GNFA $G$, CONVERT($G$) returns a regular expression equivalent to $G$.

**PROOF IDEA**: Induction on the number $k$ of states of $G$.

**PROOF**: If $k=2$, $G$ has a single arrow from $q_{start}$ to $q_{accept}$ labelled by a regular expression $R$, and $L(G)=L(R)$.

If $k>2$, let $G'$ be the GNFA obtained by removing $q_{rip}$. Every accepting path in $G$ either avoids $q_{rip}$ — and is captured by $R_4$ — or passes through it, possibly looping on it, and is captured by $R_1(R_2)^*R_3$. Hence $G'$ is equivalent to $G$. 
By the induction hypothesis CONVERT($G'$) is equivalent to $G'$, hence to $G$. $\blacksquare$

---

##### THEOREM 1.70: PUMPING LEMMA FOR REGULAR LANGUAGES - (PAGE 78)
#THEOREM8

**THESIS**: If A is a regular language, then there is a number $p$ (the
pumping length) where if $s$ is any string in A of length at least $p$, then $s$ may be divided into three pieces, $s = xyz$, satisfying the following conditions:

1. $\forall i \geq 0, xy^iz \in A$,
2. $|y| > 0$, and
3. $|xy| \leq p$.

> [!info] Recall the notation where $|s|$ represents the length of string $s$, $y^i$ means that $i$ copies of $y$ are concatenated together, and $y^0$ equals $\varepsilon$.

> [!warning] Observe that without **condition 2** the theorem would be trivially true. **Condition 3** states that the pieces x and y together have length at most p. It is an extra technical condition that we occasionally find useful when proving certain languages to be **nonregular**.

**PROOF IDEA**: Let $M$ be a DFA for $A$. We assign the pumping length $p$ to be $p = |Q|$, and we show that any string $s \in A$ of length $\geq p$ may be broken into $xyz$. If there are no strings like that, the theorem becomes **vacuously true**.

If such a string exists, consider the sequence of states that $M$ goes through when computing it. It starts in $q_1$ and goes on until it reaches the end in an accept state, because $s \in A$ and $M$ accepts $s$. If we let $n$ be the length of $s$, the sequence of states has length $n + 1$. Because $n$ is at least $p$, we know that $n + 1$ is greater than $p$, the number of states of $M$. Therefore we occur in the **pigeonhole principle**.

> [!info] THE PIGEONHOLE PRINCIPLE:
> It is a fancy name for the rather obvious fact that if $p$ pigeons are placed into fewer than $p$ holes, some hole has to have more than one pigeon in it.

Example of the repetition of $q_9$:

```mermaid
graph BT
    %% Definizione dei simboli della stringa
    s1[s1]
    s2[s2]
    s3[s3]
    s4[s4]
    s5[s5]
    s6[s6]
    dots[...]
    sn[sn]
    end_empty[ ]

    %% Definizione degli stati e frecce verso l'alto
    q1 --> s1
    q3 --> s2
    q20 --> s3
    q9_1(((q9))) --> s4
    q17 --> s5
    q9_2(((q9))) --> s6
    q6 --> dots
    q35 --> sn
    q13 --> end_empty

    %% Stili per rendere i simboli della stringa come semplice testo
    style s1 fill:none,stroke:none,font-weight:bold,font-size:18px
    style s2 fill:none,stroke:none,font-weight:bold,font-size:18px
    style s3 fill:none,stroke:none,font-weight:bold,font-size:18px
    style s4 fill:none,stroke:none,font-weight:bold,font-size:18px
    style s5 fill:none,stroke:none,font-weight:bold,font-size:18px
    style s6 fill:none,stroke:none,font-weight:bold,font-size:18px
    style dots fill:none,stroke:none,font-weight:bold,font-size:18px
    style sn fill:none,stroke:none,font-weight:bold,font-size:18px
    style end_empty fill:none,stroke:none
```

After dividing it:

```mermaid
graph LR
    q1((q1)) -->|x| q9((q9))
    q9 -->|y| q9
    q9 -->|z| q13(((q13)))
```

Now consider for example running $M$ on input $xyyz$: it starts with $q_1,\dots,q_9$, then repeats twice $q_9,\dots,q_9$, and finishes in the accept state $q_{13}$ thanks to $z$. Similarly every $xy^iz$ is accepted, so the division satisfies **condition 1**.

For **condition 2** we already have it, because $y$ is the part of $s$ between two different occurrences of the state $q_9$.

In order to get **condition 3**, we make sure that $q_9$ is the first repetition in the sequence. By the **pigeonhole principle**, the first $p + 1$ states in the sequence must contain a repetition. Therefore, $|xy| \leq p$.

**PROOF**:
Let $M = (Q, \Sigma, \delta, q_0, F)$ and $p = |Q|$. Let $s = s_1\cdots s_n$ be a string in $A$ of length $n \geq p$. Let $r_1,\dots,r_{n+1}$ be the sequence of states visited while processing $s$, so that
$$r_1 = q_0, \qquad r_{i+1} = \delta(r_i, s_i) \text{ for } 1 \leq i \leq n, \qquad r_{n+1} \in F.$$
This sequence has length $n + 1$, which is at least $p + 1$. Among the first $p + 1$ elements two must be the same state, by the **pigeonhole principle**. We call the first of these $r_j$ and the second $r_l$, with $j < l \leq p + 1$.

Now let
$$x = s_1\cdots s_{j-1}, \qquad y = s_j\cdots s_{l-1}, \qquad z = s_l\cdots s_n.$$
Then:

1. Reading $y$ from $r_j$ returns to $r_l = r_j$, so for every $i \geq 0$ the run on $xy^iz$ ends in $r_{n+1} \in F$; hence $xy^iz \in A$;
2. $|y| = l - j > 0$;
3. $|xy| = l - 1 \leq p$, because $l \leq p + 1$.

Thus all conditions of the **pumping lemma** are satisfied. $\blacksquare$

> [!info] We can demonstrate non regularity by contradiction of the lemma, see page 80.