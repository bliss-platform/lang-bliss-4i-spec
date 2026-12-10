# Function Specification

**Bliss Language Specification — Construct Specification (§I–§III)**

## Abstract

This specification defines the formal mathematical structure of a Bliss *function* construct ($FX$) (§I). It formalizes $FX = (M, FH, B)$ as an ordered 3-tuple pairing a unique nominal identifier $M$ with a function header description $FH$ \[1\] and a block $B$ \[2\], establishes mutual exclusivity between $M$ and the constituent parameter identifiers of $FH$ alongside unrestricted block composition (§II), and specifies that $FX$ defines a purely structural function schema devoid of intrinsic operational semantics (§III).

## I. Function Construct

A Bliss *function* is mathematically defined as a well-formed ordered 3-tuple:

$$
FX = (M,\ FH,\ B)
$$

where:

1. $M$ is a unique nominal identifier (§I.A);
2. $FH \in \mathfrak{F}_0$ is a valid function header description governed by the Function Header Description specification \[1, §II, §IV\] (§I.B);
3. $B \in \mathfrak{B}_0$ is a valid block governed by the Block Specification \[2, §I–§II\] (§I.C).

### I.A Unique Identifier ($M$)

The symbol $M$ is a unique nominal identifier designating the function construct $FX$ within the domain of valid function constructs $\mathfrak{X}_0$. It distinguishes one function schema definition from another even when two function constructs share identical function header descriptions and blocks (§III).

### I.B Function Header Component ($FH$)

The second component $FH$ is a well-formed function header description \[1, §II\]:

$$
FH = \bigl(G,\ (TS_1, TS_2, \ldots, TS_N)\bigr), \quad N \ge 0
$$

where $G$ is a type expression and each constituent parameter $TS_i$ ($1 \le i \le N$) is a well-formed type construct carrying a declaration identifier $M_i$ \[1, §II.B\].

### I.C Block Component ($B$)

The third component $B$ is a well-formed block \[2, §I\]:

$$
B = \bigl((0, E_0),\ (1, E_1),\ \ldots,\ (n - 1, E_{n-1})\bigr), \quad n \ge 0
$$

consisting of a finite, strictly ordered, zero-indexed sequence of index–entity pairs $(i, E_i)$, including the empty block $B_{\emptyset} = ()$ ($n = 0$) \[2, §I.B\].

## II. Structural Properties of $FX$

Let $\mathfrak{X}_0$ denote the domain of all well-formed function constructs $FX = (M, FH, B)$ governed by §I. Every construct $FX \in \mathfrak{X}_0$ satisfies the following structural properties:

1. **Mutual Exclusivity of Identifiers:** Within the construction of $FX = \bigl(M, (G, (TS_1, \ldots, TS_N)), B\bigr)$, the function identifier $M$ and the declaration identifiers $M_1, M_2, \ldots, M_N$ of all constituent type constructs $TS_1, TS_2, \ldots, TS_N$ inside $FH$ (§I.B) must be mutually exclusive (pairwise distinct):

$$
M \notin \{M_1, M_2, \ldots, M_N\} \quad\text{and}\quad \bigl\vert{}\{M, M_1, M_2, \ldots, M_N\}\bigr\vert{} = N + 1
$$

Equivalently, $M \neq M_i$ for all $1 \le i \le N$, while pairwise distinctness among $M_1, \ldots, M_N$ ($M_i \neq M_j$ for all $1 \le i < j \le N$) is inherited directly from the well-formedness of $FH \in \mathfrak{F}_0$ \[1, §II.C\]. When $N = 0$, $\{M_1, \ldots, M_N\} = \emptyset$ and the exclusivity condition is trivially satisfied.

2. **Unrestricted Block Composition:** Beyond requiring $B \in \mathfrak{B}_0$ to satisfy the standalone structural invariants of the Block Specification \[2, §II\], the construction of $FX$ imposes no additional structural, arity, or content restrictions upon the block $B$:

$$
\forall\, M,\; \forall\, FH \in \mathfrak{F}_0 \text{ satisfying identifier mutual exclusivity},\; \forall\, B \in \mathfrak{B}_0:\quad (M, FH, B) \in \mathfrak{X}_0
$$

In particular, $FX$ does not constrain the length $n \ge 0$ of $B$, permits empty blocks ($B = ()$), places no body-driven coupling or filtering constraints between the entities $E_0, \ldots, E_{n-1}$ of $B$ and the components of $FH$, and allows unrestricted repetition of block entities \[2, §II.3\].

## III. Semantic Properties

Within the Bliss language specification, a function construct $FX$ (§I) possesses no intrinsic execution, behavioral, or operational semantics of its own:

$$
\mathrm{Function} \neq \mathrm{Semantics}
$$

Specifically, $FX = (M, FH, B)$ is purely an inert mathematical object that defines a formal *function schema* associating a unique nominal identifier $M$ with a structural signature $FH$ and a structural sequence $B$:

1. **Schema-Only Definition:** $FX$ specifies no evaluation model, invocation protocol, control-flow dispatch, variable binding rules, memory state transitions, or side-effect semantics;
2. **External Consumption:** Any operational interpretation, execution semantics, or binding behavior over $FX$ resides exclusively outside this specification and may be defined independently by external operators that consume $FX$ as a formal schema object.

## References

1. Bliss Language Specification, *Function Header Description — Dimension Specification*, §I–§IV.
2. Bliss Language Specification, *Block Specification — Structural Specification*, §I–§III.