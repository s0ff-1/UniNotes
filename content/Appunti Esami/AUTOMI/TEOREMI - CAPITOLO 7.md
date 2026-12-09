___
##### THEOREM 7.8 : MULTITAPE → SINGLE-TAPE - (PAGE 282)
#THEOREM35

**THESIS**: Let $t(n)$ be a function with $t(n) \ge n$. Then every $t(n)$ time multitape Turing machine has an equivalent $O(t^2(n))$ time single-tape Turing machine.

**PROOF IDEA**: Store the contents of the $k$ tapes on the single tape, separated by `#`, and mark each virtual head with a dotted symbol. Simulate one move with two passes over the used portion of the tape.

**PROOF**: Let $M$ be a $k$-tape TM running in time $t(n)$. Construct a single-tape TM $S$ that formats its tape as
$$\#\,w_1w_2\cdots w_n\,\#\,\sqcup\,\#\,\sqcup\,\#\cdots\#$$
with $k+1$ delimiters, using a dotted version of each symbol to mark the position of the corresponding virtual head.
1. **Initialization.** $S$ writes the input on its tape and formats it to represent all $k$ tapes: this takes $O(n)$ steps.
2. **Simulating a move.** $S$ scans from the first `#` to the $(k+1)$-st `#` to determine the symbols under the virtual heads, then makes a second pass to update the tapes according to the transition function of $M$.
3. **Moving onto a blank.** If a virtual head moves right onto a `#`, $S$ writes a blank there and shifts the contents from that cell up to the rightmost `#` one unit right, making room for the new cell.

The used portion of the tape has length $O(t(n))$, because $M$ can visit at most $t(n)$ cells in $t(n)$ steps. Hence each simulated move costs $O(t(n))$, and the simulation of $t(n)$ moves costs $O(t^2(n))$. The initialization costs $O(n)$, which is absorbed because $t(n)\ge n$. Thus $S$ runs in $O(t^2(n))$ time and accepts exactly when $M$ accepts.

---
##### THEOREM 7.14 : PATH IS IN P - (PAGE 288)
#THEOREM36

**THESIS**: $PATH = \{\langle G,s,t\rangle \mid G \text{ is a directed graph that has a directed path from } s \text{ to } t\}$ is in $\mathbf{P}$.

**PROOF IDEA**: A brute-force search over all paths is exponential (there are about $m^m$ potential paths, where $m$ is the number of nodes). Use a graph search instead: successively mark all nodes reachable from $s$ by paths of length $1,2,\dots,m$.

**PROOF**: Let
$$M = \text{“On input } \langle G,s,t\rangle:$$
1. Place a mark on node $s$.
2. Repeat the following until no additional nodes are marked:
3. Scan all the edges of $G$. If an edge $(a,b)$ goes from a marked node $a$ to an unmarked node $b$, mark node $b$.
4. If $t$ is marked, accept; otherwise reject.”

Each execution of stage 3 (except the last) marks at least one new node, so stage 3 runs at most $m$ times. Stages 1 and 4 run once. Scanning the edges and testing marks is polynomial in the size of $G$, so the total running time is polynomial. Moreover $t$ is marked iff there is a directed path from $s$ to $t$, so $M$ decides $PATH$ and $PATH \in \mathbf{P}$.

---
##### THEOREM 7.15 : RELPRIME IS IN P - (PAGE 289)
#THEOREM37

**THESIS**: $RELPRIME = \{\langle x,y\rangle \mid x \text{ and } y \text{ are relatively prime}\}$ is in $\mathbf{P}$.

**PROOF IDEA**: Searching all divisors is exponential, because the value of a number is exponential in the length of its binary representation. Use the Euclidean algorithm for the greatest common divisor.

**PROOF**: Define
$$E = \text{“On input } \langle x,y\rangle:$$
1. Repeat until $y=0$:
2. Assign $x \leftarrow x \bmod y$.
3. Exchange $x$ and $y$.
4. Output $x$.”
and
$$R = \text{“On input } \langle x,y\rangle:$$
5. Run $E$ on $\langle x,y\rangle$.
6. If the result is $1$, accept; otherwise reject.”

Correctness is the classical property of the Euclidean algorithm, and $x,y$ are relatively prime iff $\gcd(x,y)=1$. For the running time, after stage 2 we have $x<y$, and after stage 3 $x>y$. Hence at the next execution of stage 2 either $x/2 \ge y$ and $x \bmod y < y \le x/2$, or $x/2<y$ and $x \bmod y = x-y < x/2$: in both cases $x$ at least halves. The same holds for $y$ every other iteration, so the loop runs at most $2\log_2 x$ and $2\log_2 y$ times, i.e. $O(n)$ times. Each iteration uses polynomial time, so $E$ and therefore $R$ run in polynomial time.

---
##### THEOREM 7.16 : EVERY CFL IS IN P - (PAGE 290)
#THEOREM38

**THESIS**: Every context-free language is a member of $\mathbf{P}$.

**PROOF IDEA**: The decider of Theorem 4.9 tries all derivations, and their number can be exponential. Replace it with **dynamic programming**: fill a table whose $(i,j)$ entry contains the variables generating the substring $w_i\cdots w_j$, using the entries for shorter substrings.

**PROOF**: Let $G$ be a CFG in Chomsky normal form generating $L$, with start variable $S$. Define
$$D = \text{“On input } w = w_1\cdots w_n:$$
1. If $w=\varepsilon$, accept if $S \to \varepsilon$ is a rule, otherwise reject.
2. For $i=1$ to $n$:
3. For each variable $A$:
4. Test whether $A \to b$ is a rule, where $b=w_i$.
5. If so, place $A$ in $\text{table}(i,i)$.
6. For $l=2$ to $n$:
7. For $i=1$ to $n-l+1$:
8. Let $j=i+l-1$.
9. For $k=i$ to $j-1$:
10. For each rule $A \to BC$:
11. If $\text{table}(i,k)$ contains $B$ and $\text{table}(k+1,j)$ contains $C$, put $A$ in $\text{table}(i,j)$.
12. If $S$ is in $\text{table}(1,n)$, accept; otherwise reject.”

By induction on the length $l$, the entry $\text{table}(i,j)$ contains exactly the variables generating $w_i\cdots w_j$: the base case is stage 4, and the inductive step is stage 11, which considers every split point and every rule. Hence $D$ accepts iff $S$ generates $w$. For the running time, stages 4–5 run $O(n)$ times; stage 6 runs $n$ times, stage 7 $n$ times, stage 9 $n$ times, and stage 10 a constant number of times (the rules of $G$). Thus the inner loop runs $O(n^3)$ times and each step is polynomial, so $D$ runs in $O(n^3)$ time.

![[cyk-theorem-7.16.gif]]

---
##### THEOREM : 2-SAT IS IN P - (LECTURE NOTES)
#THEOREM39

**THESIS**: $2SAT = \{\langle\varphi\rangle \mid \varphi \text{ is a satisfiable 2cnf-formula}\}$ is in $\mathbf{P}$.

**PROOF IDEA**: Build the implication graph $G_\varphi$: one node per literal and, for every clause $(a\lor b)$, the edges $\neg a\to b$ and $\neg b\to a$. Then $\varphi$ is satisfiable iff no variable has $x$ and $\neg x$ in the same SCC. If they are in the same SCC, no assignment works; otherwise, assigning each variable according to the topological order of the SCCs satisfies every implication, hence every clause.

**PROOF**: Let $\varphi$ be a 2cnf-formula with variables $x_1,\dots,x_n$ and $m$ clauses.

**Construction of $G_\varphi$.** The nodes are the $2n$ literals $x_i,\neg x_i$. For each clause $(a\lor b)$ add the edges $\neg a\to b$ and $\neg b\to a$; for a unit clause $(a)$ add $\neg a\to a$. The graph has $O(n)$ nodes and $O(n+m)$ edges.

**Path lemma.** If there is a path $a\Rightarrow^* b$ in $G_\varphi$ and an assignment makes $a$ true, then it makes $b$ true. This follows by induction on the length of the path, because every edge $u\to v$ comes from a clause $(\neg u\lor v)$, which forces $v$ whenever $u$ is true. Equivalently, an assignment satisfies $\varphi$ iff it satisfies all implications of $G_\varphi$.

**($\Rightarrow$)** Suppose $x$ and $\neg x$ lie in the same SCC. Then there are paths $x\Rightarrow^*\neg x$ and $\neg x\Rightarrow^* x$. If $x$ is true, the first path forces $\neg x$ true, a contradiction; if $x$ is false, then $\neg x$ is true and the second path forces $x$ true, again a contradiction. Hence no assignment satisfies $\varphi$.

**($\Leftarrow$)** Suppose no variable and its negation share an SCC. Order the SCCs topologically and define
$$x_i = \text{true} \iff \operatorname{SCC}(x_i) \text{ comes after } \operatorname{SCC}(\neg x_i).$$
The two components are distinct, so the definition is well posed.

> [!info] LEMMA: EVERY EDGE IS RESPECTED.
> For every edge $a\to b$ of $G_\varphi$, if $a$ is true then $b$ is true.
>
> **Proof:** suppose $a$ is true and $b$ is false. By the definition of the assignment, $\operatorname{SCC}(a)$ comes after $\operatorname{SCC}(\neg a)$, while $\operatorname{SCC}(b)$ comes before $\operatorname{SCC}(\neg b)$. The edge $a\to b$ gives $\operatorname{SCC}(a)\le\operatorname{SCC}(b)$; the mirror edge $\neg b\to\neg a$, produced by the same clause $(\neg a\lor b)$, gives $\operatorname{SCC}(\neg b)\le\operatorname{SCC}(\neg a)$. Chaining,
> $$\operatorname{SCC}(a)\le\operatorname{SCC}(b)<\operatorname{SCC}(\neg b)\le\operatorname{SCC}(\neg a)<\operatorname{SCC}(a),$$
> i.e. $\operatorname{SCC}(a)<\operatorname{SCC}(a)$, impossible.

Every clause $(l_1\lor l_2)$ is then satisfied: if it were false, $\neg l_1$ and $\neg l_2$ would be true, but the edge $\neg l_1\to l_2$ would force $l_2$ true — contradiction.

**Running time.** Building $G_\varphi$ takes $O(n+m)$; SCCs take $O(n+m)$ with Tarjan or Kosaraju; the check on the $n$ pairs and the assignment take $O(n)$. Overall $O(n+m)$, hence polynomial (indeed linear), so $2SAT\in\mathbf{P}$.

---