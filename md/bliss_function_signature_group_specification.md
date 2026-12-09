# Function Signature Group Specification

**Bliss Language Specification — Dimension Specification (§I–§IV)**

## Abstract

This specification defines the *function signature group* type dimension ($\mathrm{fsg} \in \mathcal{X}$) and the formal structure of a *function signature group construct* within the foundational type system of Bliss \[1\] (§I). It formalizes a function signature group as an ordered tuple associating a unique group identifier with a non-empty finite sequence of named function header entries $\bigl((M_1, FH_1), \ldots, (M_N, FH_N)\bigr)$ \[2\] subject to top-level identifier distinctness (§II), establishes the strict absence of extrinsic operational or behavioral semantics (§III), and specifies type expression admissibility for unparameterized $\mathrm{fsg}$ constructs via the function signature group index domain $\mathcal{I}_{\mathrm{fsg}}$ (§IV).

## I. Function Signature Group Dimension

Within the universal set of valid type dimensions $\mathcal{X}$, established by the foundational type system \[1, §II.B\], $\mathrm{fsg}$ is a valid type dimension:

$$
\mathrm{fsg} \in \mathcal{X}
$$

In a type construct $TC = \bigl((X, F_1, \ldots, F_n), M, G\bigr)$ \[1, §I\], when $X = \mathrm{fsg}$, the function signature group dimension classifies type expressions $G \in \mathcal{T}\bigl((\mathrm{fsg}, F_1, \ldots, F_n)\bigr)$ \[1, §II.C\] exclusively according to nominal function signature group construction identity (§IV), independent of execution semantics or behavioral interpretation (§III).

## II. Function Signature Group Construct

A *function signature group* is mathematically defined as a well-formed ordered 2-tuple:

$$
FSG = \Bigl(M,\ \bigl((M_1, FH_1),\ (M_2, FH_2),\ \ldots,\ (M_N, FH_N)\bigr)\Bigr), \quad N > 0
$$

where:

1. $M$ is a unique nominal group identifier (§II.A);
2. $\bigl((M_1, FH_1), (M_2, FH_2), \ldots, (M_N, FH_N)\bigr)$ is a non-empty finite ordered sequence of identifier–header pairs (§II.B).

### II.A Unique Group Identifier ($M$)

The symbol $M$ is a unique nominal identifier designating the function signature group construct $FSG$ within the set of valid function signature group constructs $\mathfrak{S}_0$ (§IV). It distinguishes one function signature group definition from another even when two function signature group constructs share identical sequences of named function header entries (§III).

### II.B Named Function Header Sequence ($\bigl((M_1, FH_1), \ldots, (M_N, FH_N)\bigr)$)

Each element $(M_i, FH_i)$ ($1 \le i \le N$) in the constituent sequence pairs a member declaration identifier $M_i$ with a well-formed function header description $FH_i \in \mathfrak{F}_0$ governed by the Function Header Description specification \[2, §II, §IV\]:

$$
FH_i = \bigl(G_i,\ (TS_{i,1}, TS_{i,2}, \ldots, TS_{i,k_i})\bigr), \quad 1 \le i \le N
$$

where each $TS_{i,j} = \bigl((X_{i,j}, F_{i,j,1}, \ldots, F_{i,j,m_{i,j}}), M_{i,j}, G_{i,j}\bigr)$ ($1 \le j \le k_i$) is a valid type construct \[1, §I\]. Because $FH_i$ carries no intrinsic identifier in its own definition \[2, §II\], the pairing $(M_i, FH_i)$ assigns nominal member identity within the group.

### II.C Identifier Distinctness Constraint

Within the construction of $FSG = \bigl(M, ((M_1, FH_1), \ldots, (M_N, FH_N))\bigr)$, the group declaration identifier $M$ and all member declaration identifiers $M_1, M_2, \ldots, M_N$ (§II.B) must be pairwise distinct:

$$
\bigl\vert{}\{M, M_1, M_2, \ldots, M_N\}\bigr\vert{} = N + 1
$$

Equivalently, $M \neq M_i$ for all $1 \le i \le N$, and $M_i \neq M_{i'}$ for all $1 \le i < i' \le N$.

Internal identifier distinctness within each individual $FH_i$ (among its own constituent parameter identifiers $M_{i,1}, \ldots, M_{i,k_i}$) is governed exclusively by the Function Header Description specification \[2, §II.C\]. Accordingly, constituent parameter type constructs $TS_{i,j}$ and $TS_{i',j'}$ belonging to distinct entries ($i \neq i'$) are permitted to share identical declaration identifiers ($M_{i,j} = M_{i',j'}$), and a parameter identifier $M_{i,j}$ is not constrained by $M$ or $M_1, \ldots, M_N$.

## III. Function Signature Group Construction and Semantics

Within the Bliss type system, a function signature group construct $FSG$ (§II) possesses no extrinsic semantic relation beyond defining itself as a formal mathematical tuple and enforcing its structural constraints upon its own components (§II.C):

$$
\mathrm{FunctionSignatureGroup} \neq \mathrm{Semantics}
$$

Specifically, a function signature group construct carries no behavioral interpretation, dispatch mechanism, execution ordering, state transition rule, or runtime protocol. Its sole formal content consists of:

1. Its definition as the ordered mathematical tuple $FSG = \bigl(M, ((M_1, FH_1), \ldots, (M_N, FH_N))\bigr)$ (§II);
2. Its internal structural invariants and component relations (§II.B–§II.C);
3. Its participation as a nominal index within the foundational type system (§IV).

## IV. Type Expression Admissibility

The $\mathrm{fsg}$ dimension participates in the foundational type system \[1, §II.C\] by admitting valid function signature group identifiers as type expressions.

Let $\mathfrak{S}_0$ denote the set of all valid function signature group constructs $FSG = (I, K)$ (§II) satisfying the top-level identifier distinctness constraint (§II.C), where $I$ denotes the function signature group identifier and $K = \bigl((M_1, FH_1), (M_2, FH_2), \ldots, (M_N, FH_N)\bigr)$ ($N > 0$) denotes its finite sequence of named function header pairs. Define the *function signature group index* domain $\mathcal{I}_{\mathrm{fsg}}$ by projecting $\mathfrak{S}_0$ onto its function signature group identifiers:

$$
\mathcal{I}_{\mathrm{fsg}} = \Bigl\{\, I \;\Big\vert{}\; \exists\, K = \bigl((M_1, FH_1), \ldots, (M_N, FH_N)\bigr) \text{ such that } (I, K) \in \mathfrak{S}_0 \,\Bigr\}
$$

Within the foundational type system \[1, §I, §II.C\], when $X = \mathrm{fsg}$ and no dimension modifiers are supplied, the admissible type expression domain $\mathcal{T}\bigl((\mathrm{fsg})\bigr)$ equals the complete function signature group index domain:

$$
\mathcal{T}\bigl((\mathrm{fsg})\bigr) = \mathcal{I}_{\mathrm{fsg}}
$$

Accordingly, any unparameterized function signature group type construct has the canonical form:

$$
TC = \bigl((\mathrm{fsg}),\ M',\ G\bigr), \quad G \in \mathcal{I}_{\mathrm{fsg}}
$$

uniquely resolving $G$ to its corresponding function signature group construct $(G, K) \in \mathfrak{S}_0$.

## References

1. Bliss Language Specification, *Type System — Foundational Specification*, §I–§III.

2. Bliss Language Specification, *Function Header Description — Dimension Specification*, §I–§IV.