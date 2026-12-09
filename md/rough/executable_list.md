# Execution Block

A execution block EB is defined as a well-ordered tuple ((0, C), (1, Cx), ..., (n - 1, C_n))
where C_n is a small execution expression.

Properties of this block:

1. Strict ordering - the orders matters
2. Can be empty
3. Ci can be equal to Cj (i.e no restriction on duplication)
4. Always starts from index 0