# Block Specification

**Bliss Language Specification — Structural Specification (§I–§III)**

## Abstract

This specification defines the formal mathematical structure of a *block* ($B$) within the Bliss language specification (§I). It formalizes a block as a finite, strictly ordered, zero-indexed tuple of index–entity pairs $(i, E_i)$ admitting an empty sequence ($n = 0$) and unrestricted duplication of constituent block entities (§II), and establishes its strictly structural, non-semantic nature (§III).

## I. Block Construct

A *block* $B$ is mathematically defined as a well-ordered finite tuple of length $n \in \mathbb{N}_0$ ($n \ge 0$):

$$
B = \bigl((0, E_0),\ (1, E_1),\ \ldots,\ (n - 1, E_{n-1})\bigr), \quad n \ge 0
$$

where each element is an ordered pair $(i, E_i)$ for $0 \le i \le n - 1$, associating a non-negative integer ordinal index $i \in \mathbb{N}_0$ with a *block entity* $E_i$.

### I.A Constituent Pairs and Block Entities

For any non-empty block ($n \ge 1$), the $i$-th entry ($0 \le i < n$) consists of:

1. **Ordinal Index ($i$):** A consecutive whole-number position marker $i \in \{0, 1, \ldots, n - 1\}$ identifying the exact slot of the entry within the tuple;

2. **Block Entity ($E_i$):** An elemental constituent drawn from the domain of block entities $\mathcal{E}$, whose internal syntax and operational semantics are treated as primitive parameters of this specification.

### I.B Empty Block ($n = 0$)

A block is permitted to be empty. When $n = 0$, the index range $\{0, \ldots, n - 1\}$ is empty and the block reduces to the empty tuple:

$$
B_{\emptyset} = (), \quad \lvert B_{\emptyset} \rvert = 0
$$

## II. Structural Properties

Let $\mathfrak{B}_0$ denote the domain of all well-formed blocks $B$ governed by §I. Every block $B \in \mathfrak{B}_0$ satisfies four fundamental structural properties:

1. **Strict Ordering:** A block is an ordered sequence rather than a set or multiset; the relative position of every pair $(i, E_i)$ is structurally significant. Two non-empty blocks

   $$
   B = \bigl((0, E_0), \ldots, (n - 1, E_{n-1})\bigr) \quad\text{and}\quad B' = \bigl((0, E'_0), \ldots, (m - 1, E'_{m-1})\bigr)
   $$

   are equal if and only if they have identical length and identical entities at every corresponding index:

   $$
   B = B' \iff \bigl(n = m\bigr) \;\land\; \bigl(\forall\, i \in \{0, \ldots, n - 1\}:\ E_i = E'_i\bigr)
   $$

   Any permutation of distinct block entities ($E_i \neq E_j$) across distinct positions yields a distinct block.

2. **Admissibility of the Empty Block:** The length parameter $n$ ranges over all non-negative integers $\mathbb{N}_0 = \{0, 1, 2, \ldots\}$. Consequently, $B = ()$ ($n = 0$) is a valid member of $\mathfrak{B}_0$ (§I.B).

3. **Unrestricted Entity Duplication:** No uniqueness or distinctness constraint is imposed on the block entities $E_0, E_1, \ldots, E_{n-1}$. Identical block entities may appear at multiple distinct indices within the same block:

   $$
   \exists\, i, j \in \{0, \ldots, n - 1\},\ i \neq j \text{ such that } E_i = E_j \text{ is permitted.}
   $$

   In particular, a block of length $n \ge 2$ may repeat a single block entity $E$ across every slot, $\bigl((0, E), (1, E), \ldots, (n - 1, E)\bigr)$.

4. **Zero-Based Contiguous Indexing:** Every non-empty block ($n \ge 1$) strictly begins at index $0$ and advances by unit increments through $n - 1$. That is, for a tuple $\bigl((k_0, E_{k_0}), (k_1, E_{k_1}), \ldots, (k_{n-1}, E_{k_{n-1}})\bigr)$ to constitute a valid block, its index sequence must satisfy:

   $$
   k_0 = 0 \quad\text{and}\quad k_i = i \quad \forall\, i \in \{0, 1, \ldots, n - 1\}
   $$

   Tuples starting at a non-zero index ($k_0 \neq 0$) or containing gaps between consecutive indices ($k_{i+1} \neq k_i + 1$) are ill-formed and excluded from $\mathfrak{B}_0$.

## III. Separation of Block and Semantics

A block $B$ (§I) is strictly an inert mathematical tuple that separates sequence structure from operational behavior:

$$
\mathrm{Block} \neq \mathrm{Semantics}
$$

Specifically, a block carries no extrinsic execution semantics, control-flow interpretation, evaluation order guarantees, state transition rules, or runtime context beyond defining itself as a formal ordered tuple and enforcing its structural properties (§II).