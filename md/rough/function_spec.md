# Function Specification

The bliss function is defined as the following mathematical object:

```

FX = (M, FH, B)

```

where M is a unique identifier, B is a block, and FH is a function header.

## Properties of FX

The M value of FX alongside the M values of the constituent TS inside of FH
must be mutually exclusive (i.e not same)

No restrictions on the block itself that is driven by the FX body.

## Semantic properties

The semantic properties of function does not exist in context of FX itself,
it's a mathematical object that defines the function schema.

Other operators may consume it.

## Citations

FH -> Function Header Specification
B -> Block Specification