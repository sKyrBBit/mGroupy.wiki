# Comment
mGroupy proccessor comments out from `#` to `#`
```
# TODO optimize #
# 1st line
  2nd line
  3rd line #
```
Documentation Comment
`#@Document ..#`
# Literal
| Type        | Example         | 
|:-----------:|:---------------:|
| Number      | `5.0`   `-100`   |
| Boolean     | `True`  `False` |
| Character   | `'A'`           |
| String      | `"Hello"`       |
| =>          | `x->x*x`  `2+`  |
| Group       | `[1 2 3]`       |
| Namespace   | `{nil := []}`   |
| Enumeration | `Number, Number` |
# Data(Variable)
In mGroupy, almost everything can be used as (primary) data.
```
let a := 100
let b := x->x*x
let c := [1 2 3]
let d := {a := [9 8 7 6 5]}
let e := Number, Number
```
# Basic Expression
## match
if | switch
## loop
for | while
## rescue
try | catch | finally