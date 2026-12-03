___
##### MEASURING COMPLEXITY

In the previous chapters we studied which languages are **decidable**, without caring about the **resources** needed. Complexity theory asks a finer question: which problems are solvable with a given amount of resources? The resources we consider are **time**, **space** and **nondeterminism**; here we study time.

> [!example] DEFINITION:
> Let $M$ be a **deterministic** Turing machine that halts on all inputs. The **running time** (or **time complexity**) of $M$ is the function $f: \mathbb{N} \to \mathbb{N}$, where $f(n)$ is the **maximum** number of steps that $M$ uses on any input of length $n$. We say that $M$ **runs in time** $f(n)$ and that $M$ is an $f(n)$ time Turing machine.

Customarily $n$ denotes the length of the input. We use **worst-case analysis**: the longest running time over all inputs of length $n$ (average-case analysis would consider the average). Since exact expressions are complicated, we use **asymptotic analysis**: only the highest order term, without its coefficient and without lower order terms.

###### BIG-O AND SMALL-O NOTATION

> [!example] DEFINITION:
> Let $f,g: \mathbb{N} \to \mathbb{R}^+$. We say that
> $$f(n) = O(g(n))$$
> if there exist positive integers $c$ and $n_0$ such that, for every integer $n \ge n_0$,
> $$f(n) \le c\,g(n).$$
> In this case $g(n)$ is an **asymptotic upper bound** for $f(n)$.

Intuitively, $O$ hides a constant factor.

> [!info] EXAMPLE 1:
> Let $f_1(n) = 5n^3+2n^2+22n+6$. Taking $c=6$ and $n_0=10$ shows $f_1(n)=O(n^3)$. It is also $O(n^4)$, but it is **not** $O(n^2)$.

> [!info] EXAMPLE 2:
> Let $f_2(n) = 3n\log_2 n + 5n\log_2\log_2 n + 2$. Then $f_2(n)=O(n\log n)$, because $\log n$ dominates $\log\log n$. The base of the logarithm is irrelevant, since $\log_b n = \log_2 n / \log_2 b$ and constant factors are suppressed.

> [!warning] ARITHMETIC WITH $O$:
> $$O(n^2)+O(n)=O(n^2), \qquad 2^{O(n)} = 2^{cn}, \qquad 2^{O(\log n)} = n^{O(1)} = n^c.$$
> Bounds of the form $n^c$ are **polynomial bounds**; bounds of the form $2^{n^\delta}$ (with $\delta>0$) are **exponential bounds**.

> [!example] DEFINITION:
> Let $f,g: \mathbb{N} \to \mathbb{R}^+$. We say that
> $$f(n) = o(g(n)) \quad\text{if}\quad \lim_{n\to\infty} \frac{f(n)}{g(n)} = 0.$$
> Equivalently, for every real $c>0$ there is $n_0$ such that $f(n) < c\,g(n)$ for all $n \ge n_0$.

Big-O is the analogue of $\le$, small-o of $<$.

> [!info] EXAMPLE 3:
> $$\sqrt{n}=o(n), \qquad n=o(n\log\log n), \qquad n\log\log n=o(n\log n), \qquad n\log n=o(n^2), \qquad n^2=o(n^3).$$
> But $f(n)$ is **never** $o(f(n))$.

###### ANALYZING ALGORITHMS

Consider again $A = \{0^k1^k \mid k \ge 0\}$.

> [!info] MACHINE $M_1$:
> $$M_1 = \text{“On input } w:$$
> 1. Scan across the tape and reject if a $0$ is found to the right of a $1$.
> 2. Repeat if both $0$s and $1$s remain on the tape:
> 3. Scan across the tape, crossing off a single $0$ and a single $1$.
> 4. If $0$s still remain after all the $1$s have been crossed off, or if $1$s still remain after all the $0$s have been crossed off, reject. Otherwise, if neither remains, accept.”

Stage 1 takes $O(n)$ steps; stages 2–3 perform at most $n/2$ scans of $O(n)$ steps each, so $O(n^2)$; stage 4 takes $O(n)$. Hence $M_1$ runs in $O(n^2)$ time. A smarter machine $M_2$ checks the parity of the remaining symbols and crosses off every other $0$ and every other $1$: each scan halves the number of symbols, so there are $O(\log n)$ scans of $O(n)$ steps, giving $O(n\log n)$.

> [!example] DEFINITION:
> Let $t: \mathbb{N} \to \mathbb{R}^+$. The **time complexity class** is
> $$\text{TIME}(t(n)) = \{ L \mid L \text{ is decidable by an } O(t(n)) \text{ time Turing machine} \}.$$

Therefore $A \in \text{TIME}(n^2)$ and, more strongly, $A \in \text{TIME}(n\log n)$.

###### COMPLEXITY RELATIONSHIPS AMONG MODELS

The choice of the model changes the running time, but only by a **polynomial factor**: this is why complexity theory is robust.

> [!info] THEOREM 7.8: MULTITAPE → SINGLE-TAPE.
> Let $t(n)$ be a function with $t(n) \ge n$. Then every $t(n)$ time **multitape** Turing machine has an equivalent $O(t^2(n))$ time **single-tape** Turing machine.
>
> **Proof idea:** store the $k$ tapes on the single tape, separated by `#`, and mark each virtual head with a **dotted** symbol. One move is simulated with two passes over the used portion of the tape, which has length $O(t(n))$: one pass to read the symbols under the virtual heads, one to update the tapes. Since there are $t(n)$ steps, the total is $O(t^2(n))$. The linear term $O(n)$ needed to format the tape is absorbed because $t(n)\ge n$.

> [!info] NEXT:
> Nondeterministic time (`NTIME`) and the exponential slowdown $2^{O(t(n))}$ of the deterministic simulation (Theorem 7.11) belong to §7.3, together with NP.

---

##### THE CLASS P

Polynomial differences are considered **small**, exponential differences **large**. For $n=1000$, $n^3$ is a billion (manageable) while $2^n$ is larger than the number of atoms in the universe. Exponential algorithms typically come from **brute-force search**; sometimes a deeper understanding of the problem reveals a polynomial algorithm.

All **reasonable deterministic models** are **polynomially equivalent**: each can simulate the other with only a polynomial increase in running time (Theorem 7.8 is the single-tape vs multitape case). Ignoring polynomial differences gives a theory independent of the particular model.

> [!example] DEFINITION:
> **P** is the class of languages decidable in polynomial time on a deterministic single-tape Turing machine:
> $$\mathbf{P} = \bigcup_{k \in \mathbb{N}} \text{TIME}(n^k).$$

$\mathbf{P}$ is central because:
1. it is **invariant** for all polynomially equivalent models;
2. it roughly corresponds to the class of problems **realistically solvable** on a computer.

> [!example] DEFINITION: EXPONENTIAL TIME
> $$\mathbf{EXP} = \bigcup_{k \in \mathbb{N}} \text{TIME}\!\left(2^{n^k}\right).$$
> Sipser calls this class **EXPTIME** and introduces it only later (mentioned in §7.3, defined in Chapter 9). Clearly
> $$\mathbf{P} \subseteq \mathbf{EXP}.$$
> The lecture uses $\mathbf{EXP}$ for problems solvable by brute force, e.g. `3COL` and `k-CLIQUE`.

###### EXAMPLES OF PROBLEMS IN P

We use the angle-bracket encoding $\langle\cdot\rangle$, and only **reasonable** encodings: a unary encoding of numbers is not reasonable, because it is exponentially longer than base-$k$ notation. For graphs, the size of a reasonable encoding (list of nodes and edges, or adjacency matrix) is polynomial in the number of nodes, so a running time polynomial in the number of nodes is polynomial in the input size.

**The PATH problem.** For a directed graph $G$ with nodes $s$ and $t$,
$$PATH = \{\langle G,s,t\rangle \mid G \text{ is a directed graph with a directed path from } s \text{ to } t\}.$$

A brute-force algorithm examines all potential paths: there are roughly $m^m$ of them ($m$ = number of nodes), which is exponential. The polynomial algorithm uses **graph search**.

> [!info] THEOREM 7.14: PATH $\in$ P.
> **Proof idea:** mark $s$, then repeatedly scan all edges and mark every node reachable from a marked node. Each scan adds at least one node, so there are at most $m$ scans, each polynomial in the size of $G$. Accept iff $t$ is marked.

**The RELPRIME problem.** Two numbers are **relatively prime** if $1$ is their greatest common divisor:
$$RELPRIME = \{\langle x,y\rangle \mid x \text{ and } y \text{ are relatively prime}\}.$$
Searching all possible divisors is exponential, because a number represented in binary is exponential in the length of its representation. The polynomial algorithm is the **Euclidean algorithm**, which computes $\gcd(x,y)$ by repeated `mod`.

> [!info] THEOREM 7.15: RELPRIME $\in$ P.
> **Proof idea:** the Euclidean algorithm runs in $O(n)$ iterations, because every two iterations each value is at least halved; each iteration performs a `mod` on numbers of $O(n)$ bits, which is polynomial. Accept iff the result is $1$.

**Context-free languages.** The decider from Theorem 4.9 lists all derivations, and their number can be exponential. The polynomial algorithm uses **dynamic programming**.

> [!info] THEOREM 7.16: EVERY CFL IS IN P.
> **Proof idea:** put the grammar in Chomsky normal form and fill an $n \times n$ table: entry $(i,j)$ contains the variables generating the substring $w_i\cdots w_j$. Entries are computed by increasing length, splitting each substring in all possible ways and trying all rules $A \to BC$. There are $O(n^3)$ steps, each polynomial.

###### THEOREMS LINKED:
- [[TEOREMI - CAPITOLO 7#THEOREM 7.8 MULTITAPE → SINGLE-TAPE - (PAGE 282)|THEOREM 7.8]]
- [[TEOREMI - CAPITOLO 7#THEOREM 7.14 PATH IS IN P - (PAGE 288)|THEOREM 7.14]]
- [[TEOREMI - CAPITOLO 7#THEOREM 7.15 RELPRIME IS IN P - (PAGE 289)|THEOREM 7.15]]
- [[TEOREMI - CAPITOLO 7#THEOREM 7.16 EVERY CFL IS IN P - (PAGE 290)|THEOREM 7.16]]