# Binding Specification

**Bliss Language Specification — Dimension & Construct Specification (§I–§VII)**

## Abstract

This specification defines the *bind* type dimension ($\mathrm{bind} \in \mathcal{X}$) within the foundational type system of Bliss \[1\] (§I) and the formal mathematical structure of a Bliss *binding* construct ($BD$) (§II). It formalizes a binding as an ordered 4-tuple associating a unique nominal identifier $M$ with a data construct identifier $D$ \[2\], a non-empty unordered set of distinct function signature group identifiers termed *actions* \[3\], and a non-empty sequence of *Function–Action Mappings* (FAM) pairing function constructs \[5\] with the actions they satisfy (§II). It further establishes signature completeness across the binding (§III), bidirectional soundness and coverage constraints on every FAM entry (§IV), canonical resolution under identical signature matches (§V), the strictly non-semantic nature and closed-world scope of the binding relation (§VI), and type expression admissibility for unparameterized $\mathrm{bind}$ constructs (§VII).

## I. Bind Dimension

Within the universal set of valid type dimensions $\mathcal{X}$, established by the foundational type system \[1, §II.B\], $\mathrm{bind}$ is a valid type dimension:

$$
\mathrm{bind} \in \mathcal{X}
$$

In a type construct $TC = \bigl((X, F_1, \ldots, F_n), M, G\bigr)$ \[1, §I\], when $X = \mathrm{bind}$, the bind dimension classifies type expressions $G \in \mathcal{T}\bigl((\mathrm{bind}, F_1, \ldots, F_n)\bigr)$ \[1, §II.C\] exclusively according to structural data–binding associations (§VII), independent of dispatch semantics or runtime execution behavior (§VI).

## II. Binding Construct

A Bliss *binding* is mathematically defined as a well-formed ordered 4-tuple relating a data construct identifier to a non-empty unordered set of actions and their corresponding function implementations:

$$
BD = \Bigl(M,\ D,\ \{A_1, A_2, \ldots, A_n\},\ \mathcal{F}\Bigr), \quad n > 0
$$

whose four constituent components ($M$, $D$, $\{A_1, A_2, \ldots, A_n\}$, and $\mathcal{F}$) are defined in §II.A–§II.D, with $\mathcal{F}$ specified in §II.D.

### II.A Unique Identifier ($M$)

The symbol $M$ is a unique nominal identifier designating the binding construct $BD$ within the domain of valid binding constructs $\mathfrak{R}_0$. It distinguishes one binding declaration from another even when two bindings associate identical data identifiers, action sets, and function–action mappings (§VI).

### II.B Data Component ($D$)

The second component $D$ is an admissible data construct identifier drawn directly from the data index domain $\mathcal{I}_{\mathrm{data}}$ established by the Data Type Dimension specification \[2, §IV\]:

$$
D \in \mathcal{I}_{\mathrm{data}}
$$

representing the projected nominal identifier of a valid data construct $D_p \in \mathfrak{D}_0$ ($D \neq D_p$) \[2, §IV\].

### II.C Action Set ($\mathcal{A} = \{A_1, A_2, \ldots, A_n\}$)

The third component $\mathcal{A} = \{A_1, A_2, \ldots, A_n\}$ ($n > 0$) is a non-empty finite unordered set of function signature group identifiers drawn directly from the function signature group index domain $\mathcal{I}_{\mathrm{fsg}}$ established by the Function Signature Group specification \[3, §IV\]:

$$
\mathcal{A} \subseteq \mathcal{I}_{\mathrm{fsg}}, \quad \lvert\mathcal{A}\rvert = n > 0
$$

Because $\mathcal{A}$ is a mathematical set, ordering among its elements is immaterial and all elements must be strictly unique ($A_i \neq A_j$ for all $1 \le i < j \le n$). Within the context of a binding construct, each constituent function signature group identifier $A_i \in \mathcal{A}$ is termed an *action*.

### II.D Function–Action Mapping Sequence ($\mathcal{F}$)

The fourth component $\mathcal{F}$ is a non-empty finite ordered tuple of $m > 0$ *Function–Action Mapping* (FAM) entries:

$$
\mathcal{F} = \bigl(\mathrm{FAM}_1,\ \mathrm{FAM}_2,\ \ldots,\ \mathrm{FAM}_m\bigr), \quad m > 0
$$

where each $i$-th entry ($1 \le i \le m$) is an ordered $(k_i + 1)$-tuple ($k_i \ge 1$):

$$
\mathrm{FAM}_i = \bigl(FX_i,\ A_{i,1},\ A_{i,2},\ \ldots,\ A_{i,k_i}\bigr)
$$

associating a valid function construct $FX_i = (M_{fx,i}, FH_{fx,i}, B_{fx,i}) \in \mathfrak{X}_0$ \[5, §I\] with the non-empty collection of distinct actions $\{A_{i,1}, \ldots, A_{i,k_i}\} \subseteq \mathcal{A}$ for which $FX_i$ is defined.

## III. Structural Constraints on the Binding

For every action $A \in \mathcal{A}$, §II.C and the Function Signature Group specification \[3, §IV\] guarantee the existence of a unique corresponding function signature group construct $A_p \in \mathfrak{S}_0$ with group identifier $A$. By \[3, §II\], each such construct has the canonical structure:

$$
A_p = \Bigl(A,\ \bigl((M_{A,1}, FH_{A,1}),\ (M_{A,2}, FH_{A,2}),\ \ldots,\ (M_{A,r_A}, FH_{A,r_A})\bigr)\Bigr), \quad r_A > 0
$$

where each member pair $(M_{A,j}, FH_{A,j})$ ($1 \le j \le r_A$) associates a member declaration identifier $M_{A,j}$ with a valid function header description $FH_{A,j} \in \mathfrak{F}_0$ \[4, §II\].

Let $\Sigma_{\mathcal{A}}$ denote the set of all member signature pairs $(M_{A,j}, FH_{A,j})$ declared across every action in $\mathcal{A}$:

$$
\Sigma_{\mathcal{A}} = \Bigl\{\, \bigl(M_{A,j},\ FH_{A,j}\bigr) \;\Big\vert{}\; A \in \mathcal{A},\ \pi_1(A_p) = A,\ 1 \le j \le r_A \,\Bigr\}
$$

Similarly, for each function construct $FX_i = (M_{fx,i}, FH_{fx,i}, B_{fx,i}) \in \mathfrak{X}_0$ \[5, §I\], let $\sigma(FX_i) = (M_{fx,i}, FH_{fx,i})$ denote its full signature pair, and let $\Sigma_{\mathcal{F}}$ denote the set of all full signature pairs realized across the FAM sequence $\mathcal{F}$:

$$
\Sigma_{\mathcal{F}} = \Bigl\{\, \sigma(FX_i) = \bigl(M_{fx,i},\ FH_{fx,i}\bigr) \;\Big\vert{}\; 1 \le i \le m \,\Bigr\}
$$

A well-formed binding construct $BD$ must satisfy the *signature completeness invariant*, requiring both sets of full signature pairs to be strictly equal, with no duplicate signature pairs in $\mathcal{F}$:

$$
\Sigma_{\mathcal{A}} = \Sigma_{\mathcal{F}} \quad\text{and}\quad \bigl\vert{}\Sigma_{\mathcal{F}}\bigr\vert{} = m
$$

In particular, this invariant immediately implies equality of the underlying header sets $\mathcal{H}_{\mathcal{A}} = \{ FH_{A,j} \mid (M_{A,j}, FH_{A,j}) \in \Sigma_{\mathcal{A}} \}$ and $\mathcal{H}_{\mathcal{F}} = \{ FH_{fx,i} \mid 1 \le i \le m \}$, while guaranteeing that every named signature pair declared in any constituent action $A \in \mathcal{A}$ is realized by a unique function construct in $\mathcal{F}$.

## IV. Constraints on Function–Action Mappings

Beyond global signature set completeness (§III), every individual entry $\mathrm{FAM}_i = (FX_i, A_{i,1}, \ldots, A_{i,k_i})$ ($1 \le i \le m$) in $\mathcal{F}$ must list distinct target actions ($\bigl\vert{}\{A_{i,1}, \ldots, A_{i,k_i}\}\bigr\vert{} = k_i \ge 1$) and is governed by two reciprocal structural invariants relating $\sigma(FX_i) = (M_{fx,i}, FH_{fx,i})$ to its target actions:

1. **Action Soundness:** Every action $A_{i,s}$ ($1 \le s \le k_i$) listed in $\mathrm{FAM}_i$ must belong to $\mathcal{A}$ and must declare a member pair $(M_{A_{i,s}, j}, FH_{A_{i,s}, j})$ identical across all dimensions to $\sigma(FX_i)$:

$$
\forall\, s \in \{1, \ldots, k_i\}:\quad A_{i,s} \in \mathcal{A} \;\land\; \exists\, j \in \{1, \ldots, r_{A_{i,s}}\} \text{ such that } \bigl(M_{A_{i,s}, j},\ FH_{A_{i,s}, j}\bigr) = \sigma(FX_i)
$$

No function construct $FX_i$ may be mapped to an action that does not declare its exact signature pair.

2. **Action Coverage:** Conversely, every action $A \in \mathcal{A}$ that declares a member pair $(M_{A,j}, FH_{A,j})$ matching $\sigma(FX_i)$ must be included directly in the target action list of $\mathrm{FAM}_i$:

$$
\forall\, A \in \mathcal{A},\ \forall\, j \in \{1, \ldots, r_A\}:\quad \bigl(M_{A,j},\ FH_{A,j}\bigr) = \sigma(FX_i) \implies A \in \{A_{i,1}, \ldots, A_{i,k_i}\}
$$

Equivalently, $\{A_{i,1}, \ldots, A_{i,k_i}\} = \bigl\{\, A \in \mathcal{A} \;\big\vert{}\; \exists\, j \in \{1, \ldots, r_A\}:\ (M_{A,j}, FH_{A,j}) = \sigma(FX_i) \,\bigr\}$.

## V. Resolution of Identical Signatures Across Actions

Multiple distinct actions $A_a, A_b \in \mathcal{A}$ ($A_a \neq A_b$) may independently declare member function signatures whose full signature descriptors match across all tuple dimensions. Specifically, let $(M_{a,p}, FH_{a,p})$ be a member entry of $A_a$ and $(M_{b,q}, FH_{b,q})$ be a member entry of $A_b$.

1. **Complete Dimension Match (Shared Definition):** When both the member declaration identifier and the complete function header description agree across every structural dimension,

$$
(M_{a,p},\ FH_{a,p}) = (M_{b,q},\ FH_{b,q})
$$

both actions refer to the identical signature specification. In this case, a single function construct $FX_i$ serves all matching actions simultaneously within a unified mapping entry:

$$
\mathrm{FAM}_i = \bigl(FX_i,\ \ldots,\ A_a,\ \ldots,\ A_b,\ \ldots\bigr)
$$

2. **Any Structural Mismatch (Distinct Definitions):** If any dimension of the signature tuple differs—whether the member declaration identifier differs ($M_{a,p} \neq M_{b,q}$), the return type expression differs ($G_{a,p} \neq G_{b,q}$), the parameter arity differs, or any constituent parameter type construct differs ($TS_{a,p,r} \neq TS_{b,q,r}$ in dimension, modifiers, identifier, or type expression)—then

$$
(M_{a,p},\ FH_{a,p}) \neq (M_{b,q},\ FH_{b,q})
$$

and the two signatures constitute distinct function definitions requiring separate function constructs $FX_i \neq FX_{i'}$ in $\mathcal{F}$.

## VI. Separation of Binding and Semantics

Within the Bliss language specification, a binding construct $BD$ (§II) is strictly an inert mathematical relation that separates structural association from runtime behavior:

$$
\mathrm{Binding} \neq \mathrm{Semantics}
$$

Specifically, a binding construct carries no dynamic dispatch table, method lookup algorithm, runtime polymorphism protocol, receiver passing convention, or execution order guarantees beyond defining itself as a formal mathematical tuple and enforcing the structural invariants of §III–§V.

### VI.A Closed-World Scope of Conditions

All definitions, constraints, and structural invariants stated in §I–§VII hold unconditionally as truth invariants of well-formed binding constructs and $\mathrm{bind}$ type expressions. Beyond these explicitly stated rules, no extrinsic assumption, implicit invariant, or unstated behavioral constraint may be assumed unless it arises strictly as a formal logical implication or mathematical derivation from the rules and constraints already defined in this specification and its cited foundations \[1, 2, 3, 4, 5\].

## VII. Type Expression Admissibility

The $\mathrm{bind}$ dimension participates in the foundational type system \[1, §II.C\] by admitting structured tuples that pair a projected data identifier with one or more well-formed binding constructs defined over that same data identifier.

Let $\mathfrak{R}_0$ denote the domain of all well-formed binding constructs $BD = (M, D, \mathcal{A}, \mathcal{F})$ (§II) satisfying the structural and mapping constraints of §III–§V, and let $\pi_{\mathrm{data}}(BD) = D \in \mathcal{I}_{\mathrm{data}}$ denote the projection of a binding construct onto its second component (§II.B). For any data identifier $D \in \mathcal{I}_{\mathrm{data}}$, let $\mathfrak{R}_0(D)$ denote the set of all valid binding constructs applicable to $D$:

$$
\mathfrak{R}_0(D) = \Bigl\{\, BD \in \mathfrak{R}_0 \;\Big\vert{}\; \pi_{\mathrm{data}}(BD) = D \,\Bigr\}
$$

Within the foundational type system \[1, §I, §II.C\], when $X = \mathrm{bind}$ and no dimension modifiers are supplied, the admissible type expression domain $\mathcal{T}\bigl((\mathrm{bind})\bigr)$ is defined as:

$$
\mathcal{T}\bigl((\mathrm{bind})\bigr) = \Bigl\{\, \bigl(D,\ BD_1,\ BD_2,\ \ldots,\ BD_r\bigr) \;\Big\vert{}\; D \in \mathcal{I}_{\mathrm{data}},\ 1 \le r \le \bigl\vert{}\mathfrak{R}_0(D)\bigr\vert{},\ \bigl\vert{}\{BD_1, \ldots, BD_r\}\bigr\vert{} = r,\ \forall\, i \in \{1, \ldots, r\}:\ BD_i \in \mathfrak{R}_0(D) \,\Bigr\}
$$

In this domain, the leading element $D \in \mathcal{I}_{\mathrm{data}}$ is strictly the projected nominal identifier of a valid data construct \[2, §IV\] and is not itself a data construct tuple. Every constituent binding construct $BD_i$ ($1 \le i \le r$) must belong to $\mathfrak{R}_0(D)$ (i.e., $\pi_{\mathrm{data}}(BD_i) = D$), with at least one binding construct present ($r > 0$) and the total count $r$ bounded above by the number of applicable bindings $\bigl\vert{}\mathfrak{R}_0(D)\bigr\vert{}$ defined over $D$.

Accordingly, any unparameterized $\mathrm{bind}$ type construct has the canonical form:

$$
TC = \bigl((\mathrm{bind}),\ M',\ \bigl(D,\ BD_1,\ BD_2,\ \ldots,\ BD_r\bigr)\bigr), \quad \bigl(D,\ BD_1,\ \ldots,\ BD_r\bigr) \in \mathcal{T}\bigl((\mathrm{bind})\bigr)
$$

with nominal declaration identity supplied by $M'$ in $TC$.

## References

1. Bliss Language Specification, *Type System — Foundational Specification*, §I–§III.

2. Bliss Language Specification, *Data Type Dimension — Dimension Specification*, §I–§IV.

3. Bliss Language Specification, *Function Signature Group Specification — Dimension Specification*, §I–§IV.

4. Bliss Language Specification, *Function Header Description — Dimension Specification*, §I–§IV.

5. Bliss Language Specification, *Function Specification — Construct Specification*, §I–§III.