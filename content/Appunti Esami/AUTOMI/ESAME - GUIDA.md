___

##### EXAM FORMAT

Written exam, **3 hours**, three sections: **Automi**, **Calcolabilità**, **Complessità**. Each section has **one exercise + one theorem** to state and prove.

> [!warning] TIME BUDGET
> 180 minutes / 6 questions = **30 minutes per question**. Read all six first (5 min), choose the order, then keep a hard limit per question. Leave 15 minutes at the end to re-read and close every proof with $\blacksquare$.

---

##### THE THREE CLASSES AT A GLANCE

| Signal in the language | Class | What you write |
|---|---|---|
| bounded counts ("exactly two", "at most $k$"), **parity**, **modulo**, local patterns ("contains $01$", "no two consecutive 1s"), finite language | **regular** | a DFA or a regular expression |
| **one** unbounded equality: "same number", $n=m$, balanced parentheses, $ww^R$, $x\#y$ with one count | **context-free, not regular** | PDA/CFG **and** a non-regularity proof |
| **two or more** independent unbounded equalities: $a^nb^nc^n$, $\|w\|_0=\|w\|_1=\|w\|_2$, copy $ww$ | **not context-free** | CFL pumping lemma |

---

##### TWO-MINUTE TRIAGE

Ask these questions **before writing anything**:

1. **Are there unbounded counts?**
   No → regular. (Bounded counters, parity, modulo, last $k$ symbols: all regular.)
2. **How many independent unbounded comparisons are there?**
   One → context-free candidate. Two or more → not context-free candidate.
3. **Is the split free?**
   If the language is "there exists a split with…" and there is **no marker**, try a balance function $f(k)$: often the language collapses to $\Sigma^*$ and is regular.
4. **Nested or copied?**
   $ww^R$ (reversed) → context-free: the stack matches. $ww$ (copy) → **not** context-free: two independent readings are needed.

> [!info] NO GENERAL ALGORITHM
> Classifying an arbitrary language is undecidable. These signals are heuristics that cover the exam repertoire; use them to choose **one** proof, not to try three.

---

##### PROOF TEMPLATES

**Regular.** Exhibit a DFA (or a regular expression). That is the whole proof. If the exercise asks for the minimal DFA, merge equivalent states and justify.

**Context-free, not regular.** Two mandatory parts:
1. give a PDA or a grammar → the language is context-free;
2. suppose it regular, intersect with a well-chosen regular set $R$; if $L\cap R$ is a known non-regular language, contradiction (CFLs are closed under intersection with regular languages).

**Not context-free.** CFL pumping lemma:
1. choose $s\in L$ with $|s|\ge p$ (usually after intersecting with a regular set to isolate $0^n1^n2^n$);
2. write $s=uvxyz$ with $|vxy|\le p$ and $|vy|>0$;
3. show every decomposition contradicts $uv^ixy^iz\in L$.

---

##### COMMON TRAPS

- **The marker changes everything.** $\{x\#y : |x|_0=|y|_1\}$ is context-free, not regular; $\{xy : |x|_0=|y|_1\}$ is $\{0,1\}^*$ and regular, because the split is free.
- **Free split + balance.** If $f(k)=\#_0(\text{prefix})-\#_1(\text{suffix})$ satisfies $f(0)\le0\le f(n)$ and $f(k+1)=f(k)+1$, then some $k$ has $f(k)=0$: the language is everything. Do not look for a PDA here.
- **Closure direction.** From "$L$ context-free" you get "$L\cap R$ context-free". Use the contrapositive: if $L\cap R$ is not context-free, $L$ is not context-free.
- **$ww^R$ vs $ww$.** Only the reversed copy is context-free.
- **"It would need three stacks"** is intuition, not a proof. The proof is the pumping lemma.
- **Pumping CFL:** $|vxy|\le p$ is what limits $vxy$ to at most two blocks of $0^p1^p2^p$. Without it the argument does not start.

---

##### WORKED TRIAGE (appello 08-06-2026)

| Language | Signal | Class | Proof |
|---|---|---|---|
| $\{x\#y : \|x\|_0=\|y\|_1\}$ | marker $+$ one unbounded comparison | context-free, not regular | PDA $+$ intersection with $0^*\#1^*$ |
| $\{xy : \|x\|_0=\|y\|_1\}$ | free split $+$ balance | regular ($\Sigma^*$) | balance $f(k)$ and intermediate value |
| $\{w :$ exactly two 1s, even number of 0s$\}$ | bounded count $+$ parity | regular | DFA with 8 states |
| $\{w : \|w\|_0=\|w\|_1=\|w\|_2\}$ | three independent equalities | not context-free | pumping on $0^n1^n2^n$ |

---

##### IF THE FIRST HYPOTHESIS FAILS

- You cannot build the DFA because you need **unbounded counting** → it is not regular.
- The CFL pumping contradicts **no** decomposition → it may be context-free (or $s$ was chosen poorly).
- Pumping works immediately → not context-free.

> [!info] RULE OF THUMB
> One proof, chosen from the signals. If it gets stuck, change class. Never write all three.

###### THEOREMS LINKED:
- [[TEOREMI - CAPITOLO 1#THEOREM 1.39 EQUIVALENCE OF NFAs AND DFAs - (PAGE 55)|1.39]]
- [[TEOREMI - CAPITOLO 2#THEOREM 2.34 PUMPING LEMMA FOR CONTEXT-FREE LANGUAGES - (PAGE 125)|2.34]]