#Well Formed Formula

A well formed formula is a [Sentence](Sentence) that contains some terms

Examples:
```
'@?X' <= '@and' <= '@and(A)' <= '@and(A, B)' == '@and(B, A)'

Wff               [Sentence](Sentence)
'@and'        <= 'and'
'@and(A)'     <= 'and(A)'
'@and(A, B)'  <= 'and(A, B)'
'@and(?A)'    <= 'and(B)'
'@?f(y)'      <= 'Sum(s(x), y, *(z,2))   -Note: '@?f' is both a Wff and a Variable
'@?f(?x)'     <= 'Sum(s(a), +(5, b), *(3,c))   -Note: '?x' could be 's(a)', 'b', or 'c'
```

Note: 
* ? before a symbol denotes that the symbol is a [Variable](Variable)
* @ before a symbol denotes that the symbol is a Wff