# Action Specification

An action is defined mathematically as:

AX = (M, (FH1, FH2, ..., FHN))

where M is the unique identifier and FH_i are function header
description defined in the Function Header Description

## Restriction on the construction of the AX

The only restriction is that all participating identifiers (M)
of AX, FH, TC and any other construct that uses M as it's definition
must be distinct.

## Action as a type dimension.

Action can be used as a type dimension as well.

I_ax = { I | there exist K = (FH1, ..., FHN) such that (I, K) belongs to A_0 }

where A_0 is all valid action construction.

## Action Constructiona and semantics

Actions themselves also don't have any semantic relation other than defining
itself as a mathematical object (tuple) and it's relation with it's own
components (the constraints)