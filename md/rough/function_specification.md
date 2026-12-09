# Function Header Description

A function header is mathematically defined as follows:

```
FX = (M, G, (TS1, TS2, ..., TSN))

```

Where M is a unique identifier
G is a type expression (Type System, 1.D)
and TS_i are Type Construct (Type System, 1, eqn. 1)

Function header description also participates in
the type system admissibility as a Type Expression G.

Let F_0 denote the set of all valid function header description,
then we define a function index, I_fx as:

I_fx = { (G, (TS1, TS2, ..., TSN)) | there exist M such that 
(M, G, (TS1, TS2, ..., TSN)) belongs to F_0 }

Now, we can produce the type admissibility criteria, that when X = function,
and no modifiers are passed, then G belongs to I_fx

Some properties of the function header description:

The function header description does not imply execution context, memory
layout, or any kind of semantics other than the relation of the ordered
pair, it's admissibility on the type system and it's usage.