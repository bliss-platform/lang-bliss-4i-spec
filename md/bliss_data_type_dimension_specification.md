# Data Type Dimension

**Bliss Language Specification — Dimension Specification (§I–§V)**

---

## Abstract

This specification defines the *data* type dimension ($\mathrm{data} \in \mathcal{X}$) within the foundational type system of Bliss [1] (§I). It formalizes a data construct as an ordered tuple of construction index and offset-size pairs with a derived footprint (§II), establishes spatial classification properties (§II.D) and the strict separation between physical layout and semantic interpretation (§III), defines the general construction alongside its canonical special cases (§IV), and specifies type expression admissibility for unparameterized $\mathrm{data}$ constructs (§V).

---

## I. Data Dimension

Within the universal set of valid type dimensions $\mathcal{X}$, established by the foundational type system [1, §II.B], $\mathrm{data}$ is a primitive type dimension:

$$\mathrm{data} \in \mathcal{X}$$

In a type construct $TC = \bigl((X, F_1, \ldots, F_n), M, G\bigr)$ [1, §I], when $X = \mathrm{data}$, the data dimension classifies type expressions $G \in \mathcal{T}\bigl((\mathrm{data}, F_1, \ldots, F_n)\bigr)$ [1, §II.C] exclusively according to their spatial extent and internal layout organization, independent of value semantics or operational behavior (§III).

---

## II. Data Construct

A construct governed by the data dimension (§I) is a well-defined ordered tuple:

$$D = \bigl(I,\ (o_1, s_1),\ \ldots,\ (o_k, s_k)\bigr), \quad k \ge 1$$

where $I$ is the construction index (§II.A) and the sequence of pairs forms the blueprint $BP$ (§II.B), from which the total footprint $FP$ (§II.C) is derived.

### II.A Construction Index

The construction index $I$ is used as an identifier for the data construct. It serves solely as a nominal designator distinguishing one data layout definition from another, even when two constructs share identical blueprints (§III).

### II.B Blueprint and Fundamental Constraints

The blueprint $BP = \bigl((o_1, s_1), \ldots, (o_k, s_k)\bigr)$ specifies the internal spatial arrangement of a data construct as a finite ordered sequence of offset-size pairs ($k \ge 1$). Every pair $(o_i, s_i)$ must have a whole-number offset and a strictly positive size:

$$o_i \in \mathbb{N}_0,\quad s_i \in \mathbb{N}^+, \quad \forall\, 1 \le i \le k$$

Each pair $(o_i, s_i)$ defines a non-empty constituent bit interval $R_i = [o_i, o_i + s_i)$ beginning at offset $o_i$ and spanning $s_i$ bits.

### II.C Derived Footprint

Because $k \ge 1$ and every constituent interval $R_i = [o_i, o_i + s_i)$ is strictly non-empty, the total memory footprint $FP$ is derived as the upper spatial bound spanned by all constituent intervals:

$$FP(D) = \max_{1 \le i \le k} (o_i + s_i)$$

How $FP(D)$ compares against the nominal sum of the constituent sizes $\sum_{i=1}^{k} s_i$ is governed by the spatial properties (§II.D) and structural cases (§IV) of the construct.

### II.D Spatial Classification Properties

Let $R_i = [o_i, o_i + s_i)$ denote the $i$-th constituent interval of $BP$ (§II.B). A data construct is classified exhaustively as follows:

1. **Disjoint vs. Intersecting:** $BP$ is *disjoint* if all constituent intervals are pairwise non-overlapping:
   $$R_i \cap R_j = \emptyset, \quad \forall\, 1 \le i < j \le k$$
   In a disjoint construct, no bits are shared across regions, so $FP(D) \ge \sum_{i=1}^{k} s_i$ (depending on packing, §II.D.3). Conversely, if there exists $i \neq j$ such that $R_i \cap R_j \neq \emptyset$, $BP$ is *intersecting*, and if intersections outweigh inter-region gaps, $FP(D)$ shrinks strictly below the nominal sum of the constituent sizes $\bigl(FP(D) < \sum_{i=1}^{k} s_i\bigr)$.

2. **Ordered vs. Unordered:** $BP$ is *ordered* if constituent offsets are non-decreasing ($o_1 \le o_2 \le \cdots \le o_k$); otherwise, if there exists $1 \le i < k$ such that $o_i > o_{i+1}$, $BP$ is *unordered*. Ordering determines offset monotonicity without altering $FP(D)$.

3. **Packed vs. Unpacked:** Packing applies exclusively to disjoint constructs. A disjoint construct is *packed* if its constituent intervals cover $[0, FP(D))$ with zero gaps:
   $$\bigcup_{i=1}^{k} R_i = [0, FP(D)) \iff FP(D) = \sum_{i=1}^{k} s_i$$
   A disjoint construct is *unpacked* whenever $\bigcup_{i=1}^{k} R_i \subsetneq [0, FP(D))$ (equivalently, $\bigcup_{i=1}^{k} R_i \neq [0, FP(D))$), where inter-region gaps cause $FP(D) > \sum_{i=1}^{k} s_i$.

---

## III. Separation of Data and Interpretation

Within the Bliss type system, the data dimension (§I) governs structural organization and spatial extent alone; semantic interpretation is strictly outside its scope:

$$\mathrm{Data} \neq \mathrm{Interpretation}$$

Two distinct constructs $D_1 = (I_1, BP_1)$ and $D_2 = (I_2, BP_2)$ with $I_1 \neq I_2$ may possess identical blueprints while still representing potentially incompatible semantics, subject to interpretation by consumers of these definitions.

---

## IV. Constructions and Canonical Special Cases

Any tuple $D = (I, BP)$ satisfying the fundamental constraints (§II.B) constitutes a valid data construct. The following subsections formalize the unrestricted general construction and its canonical special cases. Examples below illustrate conceptual structures and do not prescribe concrete surface syntax.

### IV.A General Construction

In the *general construction*, no structural restrictions are imposed beyond the fundamental constraints of §II.B. Consequently, arbitrary combinations of partial intersections, partial inter-region gaps, zero-gap contiguity, and unordered offsets may coexist within a single blueprint:

$$D = \bigl(\mathrm{gen},\ (0, 16),\ (8, 24),\ (40, 32)\bigr), \quad FP(D) = 72$$

In this example, the first two intervals $[0, 16)$ and $[8, 32)$ partially intersect over $[8, 16)$, a gap spans $[32, 40)$, and the third interval $[40, 72)$ determines the derived footprint $FP(D) = 72$. All subsequent classifications arise as special cases of this general construction.

### IV.B Primitive Constructions

An individual primitive datum is a single-interval special case ($k = 1$) starting at offset $0$ with derived footprint $FP(D) = s$:

$$D = \bigl(I,\ (0, s)\bigr)$$

Some standard primitive constructions are listed below:

| Classification | Index ($I$) | Blueprint ($BP$) | Derived $FP(D)$ |
| :--- | :--- | :--- | :--- |
| Signed Integers | $\mathrm{i8},\ \mathrm{i16},\ \mathrm{i32},\ \mathrm{i64}$ | $(0, 8),\ (0, 16),\ (0, 32),\ (0, 64)$ | $8,\ 16,\ 32,\ 64$ |
| Unsigned Integers | $\mathrm{u8},\ \mathrm{u16},\ \mathrm{u32},\ \mathrm{u64}$ | $(0, 8),\ (0, 16),\ (0, 32),\ (0, 64)$ | $8,\ 16,\ 32,\ 64$ |
| Floating Point | $\mathrm{f32},\ \mathrm{f64}$ | $(0, 32),\ (0, 64)$ | $32,\ 64$ |
| Byte | $\mathrm{byte}$ | $(0, 8)$ | $8$ |

Types of equal width share identical blueprints and derived footprints; their distinction resides solely in $I$ (§III).

### IV.C Homogeneous Constructions

A *homogeneous* construct is a special case composing $k \ge 1$ regions of uniform size $s_1 = \cdots = s_k = s$ (nominal sum $k \cdot s$). Homogeneous blueprints are always ordered (§II.D) and are sub-classified into three structural properties:

1. **Homogeneous Disjoint Packed ($\mathrm{HDP}$):** Disjoint regions are contiguous with zero gaps, so $FP(D) = k \cdot s$ with $o_i = (i - 1)s$ for $1 \le i \le k$:
   $$D = \bigl(I,\ (0, s),\ (s, s),\ \ldots,\ ((k - 1)s, s)\bigr)$$
   For example, a sequence $\mathrm{seq}\langle 32, 10 \rangle$ satisfies $\mathrm{HDP}$ with $FP(D) = 320$:
   $$D = \bigl(\mathrm{seq}\langle 32, 10 \rangle,\ (0, 32),\ (32, 32),\ (64, 32),\ \ldots,\ (288, 32)\bigr), \quad FP(D) = 320$$
   Here, $\mathrm{seq}\langle a, b \rangle$ is a shorthand denoting an $\mathrm{HDP}$ sequence of element size $a$ (in bits) and $b$ entries.

2. **Homogeneous Disjoint Unpacked ($\mathrm{HDUP}$):** Disjoint regions share uniform size $s$ while inter-region stride gaps expand the derived footprint strictly beyond the nominal sum ($FP(D) > k \cdot s$). For example, $\mathrm{strided}\langle 32, 10 \rangle$ with uniform $32$-bit inter-region gaps satisfies $\mathrm{HDUP}$ with $FP(D) = 608$:
   $$D = \bigl(\mathrm{strided}\langle 32, 10 \rangle,\ (0, 32),\ (64, 32),\ (128, 32),\ \ldots,\ (576, 32)\bigr), \quad FP(D) = 608$$
   Here, $\mathrm{strided}\langle a, b \rangle$ is a shorthand denoting an $\mathrm{HDUP}$ sequence of element size $a$ (in bits) and $b$ entries separated by arbitrary gaps (at least one) of size $g > 0$.

3. **Homogeneous Intersecting ($\mathrm{HI}$):** Regions share uniform size $s$ with overlapping intervals ($o_{i+1} < o_i + s$), compressing the derived footprint strictly below the nominal sum ($FP(D) < k \cdot s$) whenever intersections dominate any gaps (if present) in the sequence:
   $$D = \bigl(\mathrm{win}\langle 32, 4 \rangle,\ (0, 32),\ (16, 32),\ (32, 32),\ (48, 32)\bigr), \quad FP(D) = 80$$

### IV.D Heterogeneous Constructions

A *heterogeneous* construct is a special case composing $k \ge 1$ regions of independently specified sizes $s_1, s_2, \ldots, s_k$. Heterogeneous blueprints may be ordered or unordered, and are sub-classified into three structural properties:

1. **Heterogeneous Disjoint Packed ($\mathrm{EDP}$):** Disjoint regions cover $[0, FP(D))$ with zero gaps, so $FP(D) = \sum_{j=1}^{k} s_j$. When ordered, $o_i = \sum_{j=1}^{i-1} s_j$:
   $$D = \bigl(\mathrm{rec1},\ (0, 32),\ (32, 8)\bigr), \quad FP(D) = 40$$

2. **Heterogeneous Disjoint Unpacked ($\mathrm{EDUP}$):** Disjoint regions leave inter-region gaps, increasing the derived footprint strictly above the sum of constituent sizes $\bigl(FP(D) > \sum_{j=1}^{k} s_j\bigr)$, and may be unordered:
   $$D = \bigl(\mathrm{rec2},\ (32, 32),\ (0, 8)\bigr), \quad FP(D) = 64$$

3. **Heterogeneous Intersecting ($\mathrm{EI}$):** At least two regions overlap ($R_i \cap R_j \neq \emptyset$), compressing the derived footprint relative to the nominal sum $\bigl(FP(D) < \sum_{j=1}^{k} s_j\bigr)$ when intersections dominate any gaps (if present):
   $$D = \bigl(\mathrm{overlay},\ (0, 32),\ (0, 8)\bigr), \quad FP(D) = 32$$

---

## V. Type Expression Admissibility

Let $\mathfrak{D}_0$ denote the set of all valid data constructs $D = (I, BP)$ (§II) satisfying the fundamental constraints (§II.B). Let $\mathcal{I}_{\mathrm{data}}$ be defined as the *data index domain*, formed by projecting $\mathfrak{D}_0$ onto its construction indices:

$$\mathcal{I}_{\mathrm{data}} = \bigl\{\, I \;\big|\; \exists\, BP \text{ such that } (I, BP) \in \mathfrak{D}_0 \,\bigr\}$$

Within the foundational type system [1, §I, §II.C], when $X = \mathrm{data}$ and no dimension modifiers are supplied, the admissible type expression domain $\mathcal{T}\bigl((\mathrm{data})\bigr)$ equals the complete data index domain:

$$\mathcal{T}\bigl((\mathrm{data})\bigr) = \mathcal{I}_{\mathrm{data}}$$

Accordingly, any unparameterized data type construct has the canonical form $TC = \bigl((\mathrm{data}), M, G\bigr)$ with $G \in \mathcal{I}_{\mathrm{data}}$, uniquely resolving $G$ to its corresponding construct $D \in \mathfrak{D}_0$.

---

## References

1. Bliss Language Specification, *Type System — Foundational Specifications*, §I–§III.