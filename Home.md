Welcome to the mGroupy wiki!
# summary
mGroupy is a interpreter based on [PureLisp](https://github.com/sKyrBBit/mGroupy/wiki#pure-lisp).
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
- is_atom? a -> 1 | NAN
- equal? a b -> 1 | NAN
- if a b c -> b | c
- quote a -> "a"
- lambda (SYMBOL..) a ->
- define SYMBOL lambda ->
## evaluate
Number  
  double value => Atom_new(value)  
Nil  
  => Atom_new(NAN)  
List  
  List list => Tuple_new(List_left(list), List_right(list))  
Symbol  
  char value[] => Symbol_new(value)  