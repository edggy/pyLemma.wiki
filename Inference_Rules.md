# Inference Rules

This is a tutorial on how to create your own Inference Rules

Please read [Getting Started: Basic Usage](Basic Usage) before continuing

An Inference Rule is an assumption that we make that we can easily follow

In this tutorial we will make a new inference rules, one of the [DeMorgan's Laws](https://en.wikipedia.org/wiki/De_Morgan%27s_laws)

## Example 1:  'not(and(P, Q))' therefore 'or(not(P), not(Q))'

```
inference              - The word 'inference' to denote the start of the rule
DeMorgan's: not and    - A string to name the inference rule
not(and(?P, ?Q))       - The premises of the rule (Note the '?P', since we want this to match anything)
#----                  - This is a comment, it is used here to separate the premises from the conclusion
or(not(?P), not(?Q))   - The conclusion of the rule, it is always the last line before the end
done                   - The word 'done' to denote the end of the rule
```

Here is how we would use it in a proof

```
include Rules/F Rules.inf

proof
Example Proof - Sub 1
1	not(B)							Assumption
2	and(A, B)						Assumption
3	B								And Elim Right				2
.	Contradiction					Contradiction Intro			1,3
done

proof
Example Proof
1	not(B)
2	|-(and(A, B), Contradiction)	Example Proof - Sub 1		1
3	not(and(A, B))					Not Intro					2
4	or(not(A),not(B))				DeMorgan's: not and			3
done
```