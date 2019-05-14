Welcome to the mGroupy wiki!
# summary
mGroupy is based on Pure LISP.
# Pure LISP
## data type
- Data { Atom | Tuple }
- Atom { double value }
- Tuple { Data left,right }
## function
- left (l r) -> l
- right (l r) -> r
- tuple l r -> (l r)
## special forms
- is_atom?
- equal?
- if
- quote
- lambda
- define
## evaluate
Number
double value => Atom_new(value)
Nil => Atom_new(NAN)
List => 
Symbol => 
IsAtom => 
Equal => 
If => 
Quote => 
Lambda => 
Define => 