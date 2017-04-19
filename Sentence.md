# Sentence

This is a Formal Sentence which is defined as:
> A finite sequence of symbols from a given alphabet that is part of a formal language

Sentences usually contains an operator and some number of arguments

[Wff](Wff), [Variable](Variable) and [Literal](Literal) are descendants of Sentence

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

## Constructor
To instantiate a Sentence pass it an operator and any number of arguments

Examples:
```
sen1 = Sentence('and', 'A', 'B')     -  'and(A, B)'
sen2 = Sentence('or', sen1, 'C')     -  'or(and(A, B), C)'
```

## Printers
By default a Sentence uses printers.prefixSentencePrinter to display a sentence

[@see Sentence Printers](Sentence Printers)

## Comparisons

### Map Into
Most of the comparison operators depend on the Map Into function

A Sentence maps into another sentence if there are valid substitutions to transform the first into the second

The mapInto function returns a dict of the smallest mapping of variables to sentences that if substituted 
        into this sentence would make this sentence == other, or None if there isn't such a mapping

Examples:
```
Sen1            Sen2                       Sen1.mapInto(Sen2)
'and(?A, ?B)' - 'or(P, Q)'               - None
'and(?A, ?B)' - 'and(P, Q)'              - {'and':'and', '?A':'P', '?B':'Q'}      -Note '?A' <= 'P' and '?B' <= 'Q'
'and(?A, ?B)' - 'and(A, A)'              - {'and':'and', '?A':'A', '?B':'A'}
'and(?A, ?B)' - 'and(P, ?Q)'             - {'and':'and', '?A':'P', '?B':'?Q'}
'and(?A, ?B)' - 'and(not(P), or(Q, S))'  - {'and':'and', '?A':'not(P)', '?B':'or(Q, S)'}
'?Q(A, B)'    - 'and(A, B)'              - {'?Q':'and', 'A':'A', 'B':'B'}
'@and'        - 'and(A, B, C, D)'        - {'@and':'and(A, B, C, D)'}             -Note '@and' <= 'and(A, B, C, D)'
'@and(B)'     - 'and(A, B, C, D)'        - {'@and':'and(A, B, C, D)', 'B':'B'}
'@and(?Q)'    - 'and(A, B, C, D)'        - {'@and':'and(A, B, C, D)', '?Q':'A'}
```

### <=
A sentence is '<=' another sentence if there exists a mapping of variables to sentences such that when you make the substitution in the smaller sentence it equals the larger sentence.  i.e. self.mapInto(other) is not None

Examples:
```
True:
'A'           <= 'A'
'?A'          <= 'B'
'and(?A, ?B)' <= 'and(P, Q)'
'and(?A, ?B)' <= 'and(A, A)'
'and(?A, ?B)' <= 'and(P, ?Q)'
'and(?A, ?B)' <= 'and(not(P), or(Q, S))'
'?Q(A, B)'    <= 'and(A, B)'
'@and'        <= 'and(A, B, C, D)'
'@and(B)'     <= 'and(A, B, C, D)'
'@and(?Q)'    <= 'and(A, B, C, D)'
'@and(A)'     <= '@and(A, B)'
'@?Q(A, B)'   <= 'and(A, B, C)'

False:
'A' <= 'B'
'and(?A, ?B)  <= 'or(A, B)
'and(?A, ?A)' <= 'and(A, B)'
'?Q(A, B)'    <= 'and(A, B, C)'
'@and(B)'     <= 'and(A)'
```

Note: 
* Question marks before a symbol denote that is is a [Variable](Variable)
* @ before a symbol denote it is a Wff