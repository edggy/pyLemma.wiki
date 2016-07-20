#Variables vs. Literals

Variable and Literals look the same syntactically, but are treated differently semantically. 

The biggest difference is the mapInto and comparison functions.  

Variables can map into anything

Examples:
```
'?x'.mapInto ('and(A, B)') -> {'?x':'and(A, B)'}
'?x' <  'and(A, B)'         -> True
'?x' <= 'and(A, B)'         -> True
'?x' == 'and(A, B)'         -> False
'?x' != 'and(A, B)'         -> True
'?x' >= 'and(A, B)'         -> False
'?x' >  'and(A, B)'         -> False

'?x' <  '?y'         -> False
'?x' <= '?y'         -> True
'?x' == '?y'         -> False
'?x' != '?y'         -> True
'?x' >= '?y'         -> True
'?x' >  '?y'         -> False
Note here that '?x' <= '?y' and '?x' >= '?y' are True but '?x' == '?y' is not

This could be used to check if 2 sentences are syntactically equivalent except for variable names
sen1 = 'and(?A, ?B)'
sen2 = 'and(?P, ?Q)'
if sen1  <= sen2 and sen1  >= sen2:
  print '%s and %s are syntactically equivalent except for variable names' % (sen1, sen2)

'?x' <  '?x'         -> False
'?x' <= '?x'         -> True
'?x' == '?x'         -> True
'?x' != '?x'         -> False
'?x' >= '?x'         -> True
'?x' >  '?x'         -> False
```

Literals cannot map to anything besides themselves

Examples
```
'x'.mapInto ('and(A, B)') -> None
'x' <  'and(A, B)'         -> False
'x' <= 'and(A, B)'         -> False
'x' == 'and(A, B)'         -> False
'x' != 'and(A, B)'         -> True
'x' >= 'and(A, B)'         -> False
'x' >  'and(A, B)'         -> False

'x' <  'y'         -> False
'x' <= 'y'         -> False
'x' == 'y'         -> False
'x' != 'y'         -> True
'x' >= 'y'         -> False
'x' >  'y'         -> False

'x' <  'x'         -> False
'x' <= 'x'         -> False
'x' == 'x'         -> True
'x' != 'x'         -> False
'x' >= 'x'         -> False
'x' >  'x'         -> False
```