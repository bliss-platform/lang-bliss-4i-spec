# Function Header Description

**Bliss Language Specification — Dimension Specification (§I–§IV)**

## Abstract

This specification defines the *function* type dimension ($\mathrm{function} \in \mathcal{X}$) and the formal structure of a *function header description* within the foundational type system of Bliss [1] (§I). It formalizes a function header as an ordered tuple associating a unique identifier, a type expression, and a sequence of parameterizing type constructs subject to pairwise identifier distinctness (§II), establishes its purely structural and non-operational nature (§III), and specifies type expression admissibility for unparameterized $\mathrm{function}$ constructs via the function index domain $\mathcal{I}_{\mathrm{fh}}$ (§IV).

## I. Function Dimension

Within the universal set of valid type dimensions $\mathcal{X}$, established by the foundational type system [1, §II.B], $\mathrm{function}$ is a valid type dimension:

$$
\mathrm{function} \in \mathcal{X}
$$

In a type construct $TC = \bigl((X, F_1, \ldots, F_n), M, G\bigr)$ [1, §I], when $X = \mathrm{function}$, the function dimension classifies type expressions $G \in \mathcal{T}\bigl((\mathrm{function}, F_1, \ldots, F_n)\bigr)$ [1, §II.C] exclusively according to structural signature relations (§IV), independent of execution context, memory layout, or operational semantics (§III).

## II. Function Header Description

A *function header description* is mathematically defined as a well-formed ordered 3-tuple:

$$
FH = \bigl(M,\ G,\ (TS_1, TS_2, \ldots, TS_N)\bigr), \quad N \ge 0
$$

where:

1. $M$ is a unique nominal identifier (§II.A);
2. $G$ is a type expression (§II.B);
3. $(TS_1, TS_2, \ldots, TS_N)$ is a finite ordered sequence of type constructs (§II.C).

When $N = 0$, the third component reduces to the empty sequence $()$, yielding $FH = \bigl(M, G, ()\bigr)$.

### II.A Unique Identifier ($M$)

The symbol $M$ is a unique identifier designating the function header description $FH$ within its enclosing program domain $\mathfrak{F}_0$ (§IV), distinguishing one function header declaration from another even when two headers share identical type expressions and parameter type-construct sequences.

### II.B Type Expression ($G$)

The component $G$ is a type expression governed by the foundational type system [1, §I.D], satisfying $G \in \mathcal{G}$ [1, §II.D]. Within the construction of $FH$, no additional constraints are imposed on $G$; in particular, $G$ is not required to be distinct from any constituent type expression $G_i$ ($1 \le i \le N$) appearing in $(TS_1, TS_2, \ldots, TS_N)$ (i.e., $G = G_i$ is permitted), provided all foundational conditions and admissibility rules of the type system remain satisfied [1, §II].

### II.C Type Construct Sequence ($(TS_1, TS_2, \ldots, TS_N)$)

Each element $TS_i$ ($1 \le i \le N$) in the parameter sequence is a well-formed type construct governed by the foundational type system [1, §I]:

$$
TS_i = \bigl((X_i, F_{i,1}, \ldots, F_{i,m_i}),\ M_i,\ G_i\bigr), \quad 1 \le i \le N
$$

### II.D Identifier Distinctness Constraint

Within the construction of $FH = \bigl(M, G, (TS_1, TS_2, \ldots, TS_N)\bigr)$, the header identifier $M$ and the declaration identifiers $M_1, M_2, \ldots, M_N$ of all constituent type constructs $TS_1, TS_2, \ldots, TS_N$ (§II.C) must be pairwise distinct:

$$
\bigl\vert{}\{M, M_1, M_2, \ldots, M_N\}\bigr\vert{} = N + 1
$$

Equivalently, $M \neq M_i$ for all $1 \le i \le N$, and $M_i \neq M_j$ for all $1 \le i < j \le N$.

## III. Separation of Header Description and Semantics

Within the Bliss type system, a function header description $FH$ (§II) is strictly an inert mathematical relation that separates header structure from execution behavior:

$$
\mathrm{FunctionHeader} \neq \mathrm{Semantics}
$$

Specifically, a function header description does not imply:

1. **Execution Context:** It specifies no calling convention, stack frame discipline, evaluation strategy, or runtime environment;
2. **Memory Layout:** It imposes no physical bit-level representation or storage allocation on its components beyond what is independently declared by each constituent type construct;
3. **Behavioral Semantics:** It carries no operational meaning, side-effect guarantees, or implementation body other than the structural relation of the ordered tuple, its admissibility within the type system (§IV), and its structural usage [1, §III].

## IV. Type Expression Admissibility

A function header description participates in the foundational type system as an admissible type expression $G$ under the $\mathrm{function}$ dimension.

Let $\mathfrak{F}_0$ denote the set of all valid function header descriptions $FH = \bigl(M, G, (TS_1, TS_2, \ldots, TS_N)\bigr)$ (§II) satisfying the identifier distinctness constraint (§II.D). Define the *function index* domain $\mathcal{I}_{\mathrm{fh}}$ by projecting $\mathfrak{F}_0$ onto its structural signature pairs $\bigl(G, (TS_1, TS_2, \ldots, TS_N)\bigr)$, abstracting away the declaration identifier $M$:

$$
\mathcal{I}_{\mathrm{fh}} = \Bigl\{\, \bigl(G,\ (TS_1, TS_2, \ldots, TS_N)\bigr) \;\Big\vert{}\; \exists\, M \text{ such that } \bigl(M,\ G,\ (TS_1, TS_2, \ldots, TS_N)\bigr) \in \mathfrak{F}_0 \,\Bigr\}
$$

Within the foundational type system [1, §I, §II.C], when $X = \mathrm{function}$ and no dimension modifiers are supplied, no additional restriction is placed on the $G$ component of admissible pairs: $G$ ranges freely over the universal type expression domain $\mathcal{G}$ [1, §II.D] without requiring distinctness from any constituent $G_i$ in $(TS_1, TS_2, \ldots, TS_N)$, while all standard foundational type system conditions and constraints continue to apply. The admissible type expression domain $\mathcal{T}\bigl((\mathrm{function})\bigr)$ therefore equals the complete function index domain:

$$
\mathcal{T}\bigl((\mathrm{function})\bigr) = \mathcal{I}_{\mathrm{fh}}
$$

Accordingly, any unparameterized function type construct has the canonical form:

$$
TC = \bigl((\mathrm{function}),\ M',\ G'\bigr), \quad G' \in \mathcal{I}_{\mathrm{fh}}
$$

where $G' = \bigl(G, (TS_1, TS_2, \ldots, TS_N)\bigr)$ admits any valid function header description $FH \in \mathfrak{F}_0$ matching that structural pair, independent of its declaration identifier $M$.

## References

1. Bliss Language Specification, *Type System — Foundational Specification*, §I–§III.