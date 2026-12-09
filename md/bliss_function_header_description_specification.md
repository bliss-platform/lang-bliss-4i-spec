# Function Header Description

**Bliss Language Specification — Dimension Specification (§I–§IV)**

## Abstract

This specification defines the *function* type dimension ($\mathrm{function} \in \mathcal{X}$) and the formal structure of a *function header description* within the foundational type system of Bliss \[1\] (§I). It formalizes a function header as an ordered pair associating a type expression with a sequence of parameterizing type constructs subject to pairwise identifier distinctness (§II), establishes its purely structural and non-operational nature (§III), and specifies type expression admissibility for unparameterized $\mathrm{function}$ constructs directly via the valid function header domain $\mathfrak{F}_0$ (§IV).

## I. Function Dimension

Within the universal set of valid type dimensions $\mathcal{X}$, established by the foundational type system \[1, §II.B\], $\mathrm{function}$ is a valid type dimension:

$$
\mathrm{function} \in \mathcal{X}
$$

In a type construct $TC = \bigl((X, F_1, \ldots, F_n), M, G\bigr)$ \[1, §I\], when $X = \mathrm{function}$, the function dimension classifies type expressions $G \in \mathcal{T}\bigl((\mathrm{function}, F_1, \ldots, F_n)\bigr)$ \[1, §II.C\] exclusively according to structural signature relations (§IV), independent of execution context, memory layout, or operational semantics (§III).

## II. Function Header Description

A *function header description* is mathematically defined as a well-formed ordered 2-tuple:

$$
FH = \bigl(G,\ (TS_1, TS_2, \ldots, TS_N)\bigr), \quad N \ge 0
$$

where:

1. $G$ is a type expression (§II.A);
2. $(TS_1, TS_2, \ldots, TS_N)$ is a finite ordered sequence of type constructs (§II.B).

When $N = 0$, the second component reduces to the empty sequence $()$, yielding $FH = \bigl(G, ()\bigr)$.

### II.A Type Expression ($G$)

The component $G$ is a type expression governed by the foundational type system \[1, §I.D\], satisfying $G \in \mathcal{G}$ \[1, §II.D\]. Within the construction of $FH$, no additional constraints are imposed on $G$; in particular, $G$ is not required to be distinct from any constituent type expression $G_i$ ($1 \le i \le N$) appearing in $(TS_1, TS_2, \ldots, TS_N)$ (i.e., $G = G_i$ is permitted), provided all foundational conditions and admissibility rules of the type system remain satisfied \[1, §II\].

### II.B Type Construct Sequence ($(TS_1, TS_2, \ldots, TS_N)$)

Each element $TS_i$ ($1 \le i \le N$) in the parameter sequence is a well-formed type construct governed by the foundational type system \[1, §I\]:

$$
TS_i = \bigl((X_i, F_{i,1}, \ldots, F_{i,m_i}),\ M_i,\ G_i\bigr), \quad 1 \le i \le N
$$

### II.C Identifier Distinctness Constraint

Within the construction of $FH = \bigl(G, (TS_1, TS_2, \ldots, TS_N)\bigr)$, the declaration identifiers $M_1, M_2, \ldots, M_N$ of all constituent type constructs $TS_1, TS_2, \ldots, TS_N$ (§II.B) must be pairwise distinct:

$$
\bigl\vert{}\{M_1, M_2, \ldots, M_N\}\bigr\vert{} = N
$$

Equivalently, $M_i \neq M_j$ for all $1 \le i < j \le N$.

## III. Separation of Header Description and Semantics

Within the Bliss type system, a function header description $FH$ (§II) is strictly an inert mathematical relation that separates header structure from execution behavior:

$$
\mathrm{FunctionHeader} \neq \mathrm{Semantics}
$$

Specifically, a function header description does not imply:

1. **Execution Context:** It specifies no calling convention, stack frame discipline, evaluation strategy, or runtime environment;
2. **Memory Layout:** It imposes no physical bit-level representation or storage allocation on its components beyond what is independently declared by each constituent type construct;
3. **Behavioral Semantics:** It carries no operational meaning, side-effect guarantees, or implementation body other than the structural relation of the ordered tuple, its admissibility within the type system (§IV), and its structural usage \[1, §III\].

## IV. Type Expression Admissibility

A function header description participates directly in the foundational type system as an admissible type expression under the $\mathrm{function}$ dimension.

Let $\mathfrak{F}_0$ denote the set of all valid function header descriptions $FH = \bigl(G, (TS_1, TS_2, \ldots, TS_N)\bigr)$ (§II) satisfying the identifier distinctness constraint (§II.C):

$$
\mathfrak{F}_0 = \Bigl\{\, \bigl(G,\ (TS_1, TS_2, \ldots, TS_N)\bigr) \;\Big\vert{}\; G \in \mathcal{G},\ N \ge 0,\ \bigl\vert{}\{M_1, \ldots, M_N\}\bigr\vert{} = N \,\Bigr\}
$$

Within the foundational type system \[1, §I, §II.C\], when $X = \mathrm{function}$ and no dimension modifiers are supplied, no additional restriction is placed on the $G$ component of admissible pairs: $G$ ranges freely over the universal type expression domain $\mathcal{G}$ \[1, §II.D\] without requiring distinctness from any constituent $G_i$ in $(TS_1, TS_2, \ldots, TS_N)$, while all standard foundational type system conditions and constraints continue to apply. Because $FH$ carries no separate header-level identifier, no projection is required, and the admissible type expression domain $\mathcal{T}\bigl((\mathrm{function})\bigr)$ equals the complete domain of valid function header descriptions:

$$
\mathcal{T}\bigl((\mathrm{function})\bigr) = \mathfrak{F}_0
$$

Accordingly, any unparameterized function type construct has the canonical form:

$$
TC = \bigl((\mathrm{function}),\ M',\ FH\bigr), \quad FH \in \mathfrak{F}_0
$$

where $FH = \bigl(G, (TS_1, TS_2, \ldots, TS_N)\bigr)$ directly serves as the admissible type expression of the construct, with its nominal declaration identity supplied solely by $M'$ in $TC$.

## References

1. Bliss Language Specification, *Type System — Foundational Specification*, §I–§III.