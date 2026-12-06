Bliss Language Specification - Dimension Specification

# Data Type Dimension

Dimension Specification [1 through 5]

---
Abstract
---

## 1. Data Dimension

Within the universal set of valid type dimensions X, established by the foundational type system [1, 2.B],
data is a primitive type dimension:

```
data belongs to X
```

In a type construct TC ((X, F1, ..., Fn), M, G) [1, 1], when X = data, the data dimension classifies
type expression `G belongs to T((data, F1, ..., F_n)) [1, 2.C] exclusively according to their spatial
extent and internal layout organization, independent of value semantics or operational behavior [3].

## 2. Data Construct

A construct governed by the data dimension [2] is a well-defined ordered tuple

```
D = (I, (o1, s1), ..., (o_k, s_k)), k >= 1
```

Where I is the construction index [2.A] and the sequence of pairs forms the blueprint BP [2.B], from
which the total footprint FP [2.C] is derived.

## 2.A Construction Index

The construction index I is used as an identifier for the data construct. It serves solely as a nominal
designator distinguishing one data layout definition from another, even when two constructs share identical
blueprints [3]

## 2.B Blueprint and Fundamental Constraints

The blueprint BP = ((o1, s1), ..., (o_k, s_k)) specifies the internal spatial arrangement of a data construct
as a finite ordered sequence of offset-size pairs (k >= 1). Every pair (o_i, s_i) must have a whole number
offset and a strictly positive size.

```
o_i belongs to Whole, s_i belongs to Natural, for all 1 <= i <= k
```

Each pair (o_i, s_i) defines a non-empty constituent bit interval `R_i = [o_i, o_i + s_i)` beginning at the
offset o_i and spans s_i.

## 2.C Derived Footprint

Because `k >= 1` and every constituent interval `R_i = [o_i, o_i + s_i)` is strictly non-empty, the total
memory footprint FP is derived as the upper spatial bound spanned by all constituent intervals:

```
FP(D) = max_{1<=i<=k}(o_i + s_i)
```

How `FP(D)` compares against the nominal sum of the constituent sizes `sum_{i=1}^{k}s_i` is governed by
the spatial properties [2.D] and structural cases [4] of the construct.

## 2.D Spatial Classification Properties

Let `R_i = [o_i, o_i + s_i)` denote the ith constituent interval of BP [2.B]. A data construct is classified
exhaustively as follows:

1. Disjoint vs. Intersecting: BP is disjoint if all constituent intervals are pariwise non-overlapping:

```
R_i intersection R_j = empty, for all 1 <= i < j <= k
```

In a disjoint construct, no bits are shared across regions, so `FP(D) >= sum_{i=1}^{k}s_i` (depends on packing [2.D.3]).
Conversely, if `there exists i != j` such that `R_i intersection R_j != empty`, BP is intersecting, and if the intersection
overwhelms the gap, then `FP(D)` can shrink below the nominal sum of the constituent sizes.

2. Ordered vs. Unordered: BP is ordered if constituent offsets are non-decreasing `(o1 <= o2 <= ... <= o_k)`; otherwise if
`there exists i such that o_i > o_(i+1)` BP is unordered. Ordering determines offset monotonicity without altering FP(D)

3. Packed vs. Unpacked: Packing applies exclusively to disjoint constructs [2.D.1]. A disjoint construct is packed if its
constituent intervals cover `[0, FP(D))` with zero gaps:

```
union_{i=1}^{k}R_i = [0, FP(D)) <=> FP(D) = sum_{i=1}^{k} s_i
```

A disjoint construct is unpacked whenever `union_{i=1}^{k}R_i subset [0, FP(D))`, where inter-region gaps causes
`FP(D) > sum_{i=1}^{k} s_i`

## 3. Separation of Data and Interpretation

Within the Bliss type system, the data dimension [1] governs structural organization and spatial extent alone;
semantic interpretation is strictly outside its scope:

```
Data != Interpretation
```

Two distinct constructs D1 = (I1, BP1) and D2 = (I2, BP2) with I1 != I2 may posses identical blueprints while
still representing potential incompatible semantics, subject to interpretations by consumers of these definitions.

## 4. Constructions and Canonical Special Cases

Any tuple D = (I, BP) satisfying the fundamental constraints [2.B] constitues as a valid data construct. The following
subsections formalize the unrestricted general construction and its canonical special cases. Examples below illustrate
conceptual structures and do not prescribe concrete syntax surface.

## 4.A General Construction

In the general construction, no structural restrictions are imposed beyond the fundamental constraints of [2.B, eq 3].
Consequently, arbitrary combinations of partial intersections, partial inter-region gaps, zero-gap contiguity, and
unordered offsets may coexist within a single blueprint.

```
D = (gen, (0, 16), (8, 24), (40, 32)), FP(D) = 72
```

In eq 8, the first two intervals `[0, 16)` and `[8, 32)` parially intersect over `[8, 16)`, a gap spans `[32, 40)`,
and the third interval `[40, 72)` determines the derived footprint `FP(D) = 72`. All subsequent classifications arise
as special cases of this general construction.

## 4.B Primitive Constructions

An individual primitive datum is a single interval special case `(k=1)` starting at offset 0 with derived footprint
`FP(D) = s`

```
D = (I, (0, s)) form
```

Some standard primitive constructions are listed as follows

```Table (Explicit definitions of standard primitive data constructs)

row [Classifications, Index(I), Blueprint(BP) Derived FP(D)]
row [Signed Integers, [i8->64, (0, 8), ..., (0, 64)], [8, 16, 32, 64]]
row [Unsigned Integers, [u8->64, (0, 8), ..., (0, 64)], [8, 16, 32, 64]]
row [Floating Point, [f32->64, (0, 32), ..., (0, 64)], [32, 64]]
row [Byte, byte, (0, 8), 8]

```

Types of equal width share identical blueprints and derived footprints; their distinction resides
solely in I [3]

## 4.C Homogeneous Constructions

A homogeneous construct is a special case composing k >= 1 regions of uniform size `s1 = ... = s_k = s`
(nominal sum k*s). Homogeneous blueprints are always ordered [2.D] and are sub-classified into three
structural properties

1. Homogeneous Disjoint Packed (HDP) : Disjoint regions are contiguous with zero gaps, so FP(D) = k*s with
`o_i = (i - 1)s, 1 <= i <= k`

```
D = (I, (0, s), (s, s), ..., ((k-1)s, s))
```

Example : a sequence `seq<32, 10>` satisfies HDP with FP(D) = 320

```
D = (seq<32, 10>, ...)
```

`seq<a, b>` is just a short form to say a HDP sequence of size (in bits) and entries.

2. Homogeneous Disjoint Unpacked (HDUP): Disjoint regions share uniform size s while inter-region
stride gaps expand the derived footprint strictly beyond the nominal sum. `FP(D) > k*s`

For example, `strided<32, 10>` satisfies HDUP with FP(D) = 608;

```
D = (strided<32, 10>, (0, 32), (64, 32), ...)
```

`strided<32, 10>` is a short form to say HDUP sequence of size (in bits) and entries with arbritrary gaps
(atleast one) of size `g > 0`

3. Homogeneous Intersecting (HI): Regions share uniform size s with overlapping intervals (o_(i+1) < o_i + s),
potentially compressing the derived footprint strictly below the nominal sum `(FP(D) < k * s)` when the intersection
dominates any gap (if present) in the sequence.

## 4.D Heterogeneous Constructions

A heterogeneous construct is a special case composing k>=1 regions of independently specified sizes `s1, s2, ..., s_k`.
Heterogeneous blueprints maybe ordered, or unordered, and are sub-classified into three structural properties:

1. Heterogeneous Disjoint Packed (EDP): Disjoint regions cover `[0, FP(D))` with zero gaps, so `FP(D) = sum_{j=1}^{k}s_j`.
When ordered, `o_i = sum_{j=1}^{i-1} s_j`.

```
D = (rec1, (0, 32), (32, 8)), FP(D) = 40
```

2. Heterogeneous Disjoint Unpacked (EDUP): Disjoint regions leave inter-region gaps, increasing the derived footprint
strictly above the sum of constituent sizes `(FP(D) > sum_{j=1}^{k}s_j)`, and may be unordered.

```
D = (rec2, (32, 32), (0, 8)), FP(D) = 64
```

3. Heterogeneous Intersecting (EI): At least two regions overlap `(R_i intersection R_j != empty)`, compressing the
derived footprint relative to overlapping intervals `(FP(D) < sum_{j=1}^{k} s_j)` when intersection dominates gaps (if any).

```
D = (overlay, (0, 32), (0, 8)), FP(D) = 32
```

## 5. Type Expression Admissibility

Let D_0 denote the set of all valid data constructs D = (I, BP) [2] constructed with valid data construction constraints.
Let I_data be defined as the data index domain, as the projection of D into the construction indices:

```
I_data = { I | there exist a BP such that (I, BP) belongs to D }
```

Within the foundational type system [1, 1, 2.C], when X = data and no dimension modifiers are supplied, the admissible type
expression domain `Tau((data))` equals the complete data index domain.

```
Tau((data)) = I_data
```

Accordingly, any unparameterized data type construct has the canonical form `TC = ((data), M, G)` with `G belongs to I_data`,
uniquely resolving G to it's corresponding construct D belongs to D_0

## References

[1] Bliss Language Specification, Type System - Foundational Specifications, [1-3]