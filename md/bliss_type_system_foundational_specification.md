# Type System

**Bliss Language Specification — Foundational Specification (§I–§III)**

---

## Abstract

This specification defines the foundational type system of Bliss as a formal mathematical structure termed a *type construct* (§I), together with its constituent components (§I.A–§I.D), formal admissibility semantics (§II), and structural composition rules (§III).

---

## I. Type Construct

A type construct (§I) is a well-defined ordered tuple:

$$TC = \bigl((X, F_1, F_2, \ldots, F_n),\ M,\ G\bigr)$$

where $(X, F_1, F_2, \ldots, F_n)$ is the parameterized dimension consisting of the type dimension $X$ (§I.A) and dimension modifiers $F_1, \ldots, F_n$ (§I.B), $M$ is the declaration identifier (§I.C), and $G$ is the type expression (§I.D).

### I.A Type Dimension ($X$)

A type dimension is a semantic classification that determines how a type expression is interpreted within a type construct. It establishes the admissible modifiers (§II.A), the constraints on the type expression (§II.C), and the semantic guarantees of the resulting construct.

### I.B Dimension Modifiers ($F_n$)

Dimension modifiers are components of a parameterized dimension that specialize its semantics and constraints. A type dimension may admit zero or more modifiers. Their admissibility, interpretation, and valid combinations are determined by $X$ (§II.A).

The ordered tuple $(X, F_1, \ldots, F_n)$ is called a parameterized dimension (§II.B).

### I.C Declaration Identifier ($M$)

A declaration identifier uniquely names and identifies the declared type construct within the enclosing program structure. It does not participate in the constraints imposed by the parameterized dimension upon the type expression. Identifier validity and scope are specified separately.

### I.D Type Expression ($G$)

A type expression is a mathematical object that denotes a type. It is not restricted to an atomic symbol and may consist of compound structures. Its admissibility within a type construct is determined by the associated parameterized dimension (§II.C).

---

## II. Formal Semantics

### II.A Modifier Admissibility

Let $\mathcal{F}(X)$ denote the set of admissible modifier sequences for dimension $X$ (§I.A). A modifier sequence $\mathbf{F} = (F_1, \ldots, F_n)$ (§I.B) is valid if and only if:

$$\mathbf{F} \in \mathcal{F}(X)$$

Admissibility applies to the complete sequence, including constraints on combinations of modifiers.

### II.B Parameterized Dimension Domain

Let $\mathcal{X}$ denote the set of valid type dimensions within a program. The parameterized dimension domain is:

$$\mathcal{D} = \bigl\{\, (X, F_1, \ldots, F_n) \;\big|\; X \in \mathcal{X},\ (F_1, \ldots, F_n) \in \mathcal{F}(X) \,\bigr\}$$

### II.C Type Expression Admissibility

Let $\mathcal{T}(d)$ denote the set of type expressions admissible under a parameterized dimension $d \in \mathcal{D}$ (§II.B). Within a type construct (§I):

$$G \in \mathcal{T}\bigl((X, F_1, \ldots, F_n)\bigr)$$

### II.D Universal Type Expression Domain

The universal type expression domain is the union of all admissible type expression domains within the program:

$$\mathcal{G} = \bigcup_{d \in \mathcal{D}} \mathcal{T}(d)$$

When evaluated independently of a type dimension, a type expression $G$ (§I.D) must satisfy:

$$G \in \mathcal{G}$$

---

## III. Structural Composition

Higher-order structures within the language may reference either the complete type construct $TC$ (§I) or an independent type expression $G$ (§I.D), subject to their respective admissibility constraints (§II).

The concrete representations and semantics of individual dimensions, modifiers, identifiers, and type expression structures are specified independently of this foundational specification.