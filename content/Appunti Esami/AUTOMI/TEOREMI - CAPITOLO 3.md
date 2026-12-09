---

---
---
##### THEOREM 3.13 : MULTITAPE → SINGLE-TAPE - (PAGE 177)
#THEOREM17

**THESIS**: Every multitape Turing machine has an equivalent single-tape Turing machine.

**PROOF IDEA**: Let $M$ be a multitape TM with $k$ tapes. Construct a single-tape TM $S$ that stores the contents of all $k$ tapes on its one tape, separated by the delimiter `#`, and marks the position of each virtual head with a dotted symbol. To simulate one move, $S$ scans the tape to read the symbols under the virtual heads, then makes a second pass to update the tapes.

**PROOF**:
Let $M$ have $k$ tapes. $S$ formats its tape as
$$\#\,w_1w_2\cdots w_n\,\#\,\sqcup\,\#\,\sqcup\,\#\cdots\#$$
with $k+1$ delimiters and a dotted version of each tape symbol to mark the virtual heads.
1. **Initialization.** $S$ writes the input on its tape and formats it to represent all $k$ tapes.
2. **Simulating a move.** $S$ scans from the first `#` to the $(k+1)$-st `#` to determine the symbols under the virtual heads, then makes a second pass to update the tapes according to $M$'s transition function.
3. **Moving onto a blank.** If a virtual head moves right onto a `#`, $S$ writes a blank there and shifts the contents from that cell to the rightmost `#` one unit right, making room for the new tape cell.

$S$ simulates $M$ step by step and accepts exactly when $M$ accepts.

![[figure3.14.png]]

##### ANIMATED PROCESS:

![[tm-3.13-multitape-single.gif]]


>[!info] **WHY IT WORKS**: *Invariant*: after simulating $t$ steps of $M$, the single tape holds the $k$ tapes of $M$, separated by `#`, with each virtual head marked by a dotted symbol. Base: initialization. Step: the two passes read the $k$ symbols under the heads and update them exactly as $\delta$ does; when a head moves right onto a `#`, shifting creates the new cell. Hence $S$ accepts if and only if $M$ accepts. *Cost*: the used region has $O(t(n))$ cells, so one simulated step costs $O(t(n))$; $t(n)$ steps cost $O(t^2(n))$.

---
##### COROLLARY 3.15 : TURING-RECOGNIZABLE ↔ MULTITAPE - (PAGE 178)
#COROLLARY3

**THESIS**: A language is Turing-recognizable if and only if some multitape Turing machine recognizes it.

**PROOF**: A single-tape TM is a special case of a multitape TM (take $k=1$), so every Turing-recognizable language is recognized by a multitape TM. Conversely, by Theorem 3.13, every multitape TM has an equivalent single-tape TM, so every language recognized by a multitape TM is Turing-recognizable.

---
##### THEOREM 3.16 : NONDETERMINISTIC → DETERMINISTIC - (PAGE 178)
#THEOREM18

**THESIS**: Every nondeterministic Turing machine has an equivalent deterministic Turing machine.

**PROOF IDEA**: Let $N$ be a nondeterministic TM. Construct a deterministic TM $D$ that tries all branches of $N$'s computation tree. A **depth-first** search is wrong: it could follow an infinite branch forever and never explore an accepting configuration on another branch. Use **breadth-first search**, which visits all nodes at depth $d$ before any node at depth $d+1$.

**PROOF**:
$D$ has three tapes (equivalent to one by Theorem 3.13):
1. tape 1: the input $w$, never altered;
2. tape 2: a copy of $N$'s tape on the current branch;
3. tape 3: the **address** of the current node in $N$'s computation tree.

Every node has at most $b$ children, where $b$ is the maximum number of choices given by $N$'s transition function. Addresses are strings over $\Gamma_b = \{1,\dots,b\}$: the empty string is the root, and $231$ means "second child, then third child, then first child".
1. Initially tape 1 contains $w$; tapes 2 and 3 are empty.
2. Copy tape 1 to tape 2 and set the address on tape 3 to $\varepsilon$.
3. Simulate $N$ on tape 2, using the next symbol of the address to choose among the allowed moves. If the address is exhausted or invalid, or a rejecting configuration is reached, abort this branch and go to stage 4. If an accepting configuration is reached, **accept**.
4. Replace the address by the next string in the string ordering (BFS) and go to stage 2.

BFS guarantees that every node of the tree is eventually visited until an accepting configuration is found. If $N$ has no accepting branch, $D$ may run forever; this is correct for a recognizer.

![[figure3.17.png]]

##### ANIMATED PROCESS:

![[tm-3.16-nondeterministic-deterministic.gif]]


>[!info] **WHY IT WORKS**: Addresses enumerate the nodes of the computation tree in BFS order: every node has an address, and all addresses of length $\le d$ are simulated before those of length $d+1$. Hence, if $N$ has an accepting branch of length $\ell$, $D$ reaches it after finitely many steps and accepts; if $N$ has no accepting branch, $D$ may run forever, which is correct for a recognizer. If $N$ is a decider, every branch halts, so the tree has no infinite path; being finitely branching, it is finite (König's lemma), the BFS exhausts it and $D$ rejects.

---
##### COROLLARY 3.18 : NONDETERMINISTIC RECOGNITION - (PAGE 180)
#COROLLARY4

**THESIS**: A language is Turing-recognizable if and only if some nondeterministic Turing machine recognizes it.

**PROOF**: Any deterministic Turing machine is automatically a nondeterministic Turing machine, so one direction follows immediately: every Turing-recognizable language is recognized by some nondeterministic TM. Conversely, by Theorem 3.16, every nondeterministic TM has an equivalent deterministic TM, so every language recognized by a nondeterministic TM is Turing-recognizable.

---
##### COROLLARY 3.19 : NONDETERMINISTIC DECIDABILITY - (PAGE 180)
#COROLLARY5

**THESIS**: A language is decidable if and only if some nondeterministic Turing machine decides it.

**PROOF IDEA**: A deterministic TM is automatically a nondeterministic TM, which gives one direction. For the other, modify the simulation of Theorem 3.16: if $N$ is a decider, every branch of its computation halts, so the computation tree has no infinite path. Since the tree is finitely branching, it is finite, and the BFS simulation eventually visits every node and halts.

**PROOF**: Let $N$ be a nondeterministic TM that halts on every branch. In the BFS simulation $D$ of Theorem 3.16, $D$ enumerates addresses in string order and simulates the corresponding branch of $N$'s computation tree on $w$. Because $N$ halts on every branch, the tree has no infinite path; because each node has at most $b$ children, the tree is finitely branching, hence finite. 
Therefore BFS visits all nodes and terminates: $D$ accepts if an accepting configuration is found and rejects once the tree is exhausted. Thus $D$ halts on every input and decides $L(N)$. The converse is immediate because every deterministic TM is a nondeterministic TM.