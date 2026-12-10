# Binding specification

A binding is a mathematical object that relates a data D with a tuple of
unordered actions.

Mathematically, a binding is represented as:

```
Binding = (M, D, {A1, A2, ..., An}, ((FX_1, A1, A2, ..., A_n), ..., (FX_n, A1, A2, ..., A_n)))
```

where M is a unique identifer, D is any data that belongs to the set

{ I | there exist D_p such that projection(D_p, I) = I and D_p belongs to D_0 } (cite-data type expression admissibility)

A_i is any function signature group

{ A | there exist A_p such that projection(A_p, M) = A and A_p belongs to G_0 } (cite function signature type expression admissibility)

and A_i is a set, indicating that the set must only contain unique elements only.
In context of binding, the A_i function signature group is also known as `action`. [1]

and the function definition set defined as Function-Action Mapping (FAM) defined as:

(FX_i, A1, A2, ..., A_n)

indicating for which A's the FX_i is defined for.

## Constraints of the binding structure

The binding structure must follow the following constraints for the FAM:

-> Let us consider all valid function signature group set G_0
-> for each element of our action[1], there exist a corresponding unique element of G_0 with
projection(element of G_0, M) = each_elem of action [1].

-> those elements has associated function headers FH, which we create a set from,

So we have a set of all valid function headers for the given bind.
Now, the FAM tuple elements can also form a set of function header by taking the projection of
FX_i.

The constraint is that the two function header set MUST be equal.
In plain english, the function headers defined in all the actions must also be defined in the
binding.

## Constraint of FAM

for the FAM itself, the constraint is, all action item A_i for which the FX_i is defined,
the A_i must contain atleast one function header FH that is identical to FX_i's function header.

Conversely, all A_i that has FX_i's FH in their function header MUST implement a FX_i binding.

## Conflicting case

For the case where multiple actions define the identical function - all dimensions of the tuple
matches (M, FH), then a single definition FX_i serves all the actions. Any one mismatch makes the
function definition distinct.