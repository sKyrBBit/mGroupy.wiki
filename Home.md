Welcome to the mGroupy wiki!
# official links
[twitter]()  
[gitter](https://gitter.im/groupylang/jp_forum)
# summary
mGroupy is a interpreter based on [PureLisp](https://github.com/sKyrBBit/mGroupy/wiki#pure-lisp).  
It supports Objective, Functional, [Low-Level](https://github.com/sKyrBBit/mGroupy/wiki/Low-Level-Programming).  
still under design stage.    
# analysis
## lex(flex)
lexical analysis  
```  
"nil"      { return lex_return( NIL );     }  
"is_atom?" { return lex_return( IS_ATOM ); }  
"equal?"   { return lex_return( EQUAL );   }  
"if"       { return lex_return( IF );      }  
"quote"    { return lex_return( QUOTE );   }  
"lambda"   { return lex_return( LAMBDA );  }  
"define"   { return lex_return( DEFINE );  }  
"true"     { return lex_return( TRUE );    }  
"false"    { return lex_return( FALSE );   }  
(([1-9][0-9]*)|0)(\.[0-9]*)? {  
    double temp;  
    sscanf(yytext, "%lf", &temp);  
    yylval.double_value = temp;  
    return lex_return( NUMBER );  
}  
```  
## yacc(bison)
syntax analysis  
```
sexp   : atom                 { $$ = $1;                      }  
       | LEFT list RIGHT      { $$ = $2;                      }  
       ;  
atom   : NUMBER               { $$ = Number_new($1);          }  
       | SYMBOL               { $$ = Symbol_new($1);          }  
       | IF                   { $$ = If_new();                }  
       | QUOTE                { $$ = Quote_new();             }  
       | LAMBDA               { $$ = Lambda_new();            }  
       | DEFINE               { $$ = Define_new();            }  
       | NIL                  { $$ = Nil_new();               }  
       ;  
list   : sexp                 { $$ = List_new($1, Nil_new()); }  
       | sexp list            { $$ = List_new($1, $2);        }  
       ;  
```  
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
# contents
```java
public static void main(String args[]){  
    new Interpreter.read();  
                   .Interpret();  
                   .write();  
}  
```
lex(flex)->yacc(bison)->()->llvm