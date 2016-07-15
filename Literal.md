#Literal

A Literal is the simplest [Sentence](Sentence).  It is treated as an operator with no arguments

Examples:
```
'A'
'1'
'Knight'
'WubDub'
```

Literals can only be mapped into the same Literal

Examples:
```
'A' <= 'A'        =>  True
'A' <= '?P'       =>  False
'A' <= 'and(A, B) =>  False
```