#Sentence

This is a Formal Sentence which is defined as:
> A finite sequence of symbols from a given alphabet that is part of a formal language

Sentences usually contains an operator and some number of arguments

Wff, Variable and Literal are descendants of Sentence

Examples:

```
'and(P, Q)'     -  P ∧ Q
'not(or(P, Q))' -  ¬(P ∨ Q)
'>(f(x), g(x))' -  f(x) > g(x)
'A'             -  No Arguments
'(A, B, C)'     -  No Operator
''              -  Null Sentence
```

Note: Quotes around a string in the examples means it needs to be parsed 

##Constructor
To instantiate a Sentence pass it an operator and any number of arguments

Examples:
```
sen1 = Sentence('and', 'A', 'B')     -  'and(A, B)'
sen2 = Sentence('or', sen1, 'C')     -  'or(and(A, B), C)'
```

##Printers
By default a Sentence uses printers.prefixSentencePrinter to display a sentence

[@see Sentence Printers](Sentence Printers)