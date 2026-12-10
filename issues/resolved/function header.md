So function header was initially defined with a namespace.
We are going to re-define the function header
without a name index.

This is because later on, actions and other functions can define
names themselves.

i.e

FX = (M, FH, BLOCK)
ACTION_ITEM = (M, FH)

is our task!

Affected files:
function header description
function header group

But why? what are the usage of this exactly?
-> this allows us to define, in cascade order, the type systems in more refined way.
-> header need not to be defined with it's name, rather it's block is whats connected with the name.