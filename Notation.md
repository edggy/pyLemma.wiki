# Notation

Here is the notation used in this documentation

* All [Sentences](Sentence) will be written in prefix notation because it is easier to identify the main operator and parse
* Main operator is the outer most operator of a sentence. e.g. in prefix notation it is the left most operator
* Arity is the number of arguments of an Operator
* Any formula wrapped in single quotes ('') represents the string representation of a Sentence object

    ```
    'and(A, B)'        represents a sentence with the operator 'and' with 2 arguments 'A' and 'B'
    'not(and(A, B))'   op: 'not', arg: 'and(A, B)'
    ```

* The term "symbol" means the string used to represent an Operator, [Literal](Literal) or [Variable](Variable)
* A question mark (?) before a symbol means to interpret it as a wildcard (e.g. a Variable)

    ```
    'and(?A, ?B)'    op: 'and', args: '?A' and '?B' which are Variables
    This will match any sentence that's main operator is 'and' with arity of 2

    '?P(A, B)'       op: '?P' which means an arbitrary operator, args: 'A' and 'B'
    This will match any sentence of the form '<any operator>(A, B)

    '?P(?A, ?B)'      op: '?P' , args: '?A' and '?B'
    This will match any sentence with arity 2, ''<any operator>(<any sentence>, <any sentence>)

    '?P(?A, ?A)'       op: '?P' , args: '?A' and '?A'
    This will match any sentence with arity 2, ''<any operator>(<any sentence>, <same sentence>)
    ```
* Upcomming:  An at sign (@) before a symbol means to generalize it

    ```
    '@and'        represents a generalized 'and'
    It will match:
        '@and'
        'and(A)'
        'and(A, B)'
        'and(A, B, C)'
        'and(?A)'
        'and(?A, ?B)'
        'and(?A, B, C)'
        '@and(A)'

    '@and(P)      represents a generalized 'and', but must contain the Literal 'P'
    It will match:
        '@and(P)'
        'and(P)'
        'and(P, B)'
        'and(A, B, P)'
        'and(?A, P)'
        'and(P, ?B, C)'
        '@and(P, B)'

    '@and(P, Q)   represents a generalized 'and', but must contain the Literal 'P' and 'Q'
    It will match:
        '@and(P, Q)'
        '@and(Q, P)'
        'and(P, Q)'
        'and(Q, P)'
        'and(Q, ?A, P)'
        '@and(P, Q, R)'
    ```