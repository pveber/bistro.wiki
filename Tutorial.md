# First steps with bistro

This is a step-by-step tutorial to start building and running workflows with bistro.It is assumed you completed the [installation procedure](https://github.com/pveber/bistro/) and you have a functional OCaml environment. Writing bistro workflows requires only a few simple constructs of OCaml, and this tutorial will start providing them. We'll move on to the definition of workflows using predefined components in the next section, and show how to create new components in the final section.

## Primer on the OCaml language

[OCaml](http://ocaml.org) is a *functional language*, which means in brief that variables cannot be modified. The immediate consequence of this is that for or while loops are made useless and are replaced by (possibly recursive) function calls. An OCaml program is a sequence of expressions (like `1 + 1`) or definitions introduced by the keyword `let`. For instance, the program
```ocaml
let a = 1 + 1
```
defines a variable named `a`, which has value `2`. This name can be reused in subsequent definitions, like in:
```ocaml
let a = 1 + 1
let b = 2 * a
```
A name cannot be used if it was not defined previously. If a name is used twice, the two definition coexist but only the last one is visible from the subsequent definitions. Hence, in the following program:
```ocaml
let a = 1 + 1
let b = 2 * a
let a = 1
let c = a
```
the variable `c` has value `1`.


