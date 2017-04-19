# Getting Started: Basic Usage
This is for basic usage of pyLemma, i.e. you already have printers, parsers and inference rules to use

For more advanced usage of pyLemma see [Inference Rules](Inference Rules) or the [API](API)

Before continuing please look at the [Notation](Notation) page to understand the notation used if you haven't already

The include keyword allows system variables.  It is recommended to define the "Lemma" system variable to point to the Examples directory.  This is used in many of the examples, like: "$Lemma/Rules/F Rules"

First, let's look at some inference rules from the system F using the default parsers:
```
inference              #- This denotes the start of an inference
Or Intro Left          #- This denotes the name of the inference
@A                     #- The @ interprets the symbol as a wff
#----                  #- This is a comment, '#' comments out the rest of the line
or(@A,@B)              #- This is the conclusion because it is the last line
done                   #- This concludes the inference rule
```

Let's break down what this means:
The important lines are the 3rd and 4th lines.  They mean that if we have any sentence '@A' then we can conclude 'or(@A, @B)' where '@B' is any sentence, but '@A' must be the same as line 3

Here is an example from a proof:
```
include ../Rules/F Rules.inf

proof
Ex Mid sub2
1	A										Assumption
2	not(or(A, not(A)))						Assumption
3	or(A, not(A))							Or Intro Left			1
.	Contradiction							Contradiction Intro		3, 2
done
```

Let's break this down
```
include ../Rules/F Rules.inf
```
The first line tells the parser to include all the inference rules in the file '../Rules/F Rules.inf'

```
proof
Ex Mid sub2
...
done
```
These lines tell the parser to start the proof, what the name of the proof should be and when to end

```
1	A										Assumption
2	not(or(A, not(A)))						Assumption
```
These are the assumptions we made for this proof

```
3	or(A, not(A))							Or Intro Left			1
```
We used the 'Or Intro Left' rule to or together line 1 with 'not(a)'

```
.	Contradiction							Contradiction Intro		3, 2
```
We used 'Contradiction Intro' to create a Contradiction between lines 2 and 3

Notice that each line has a specific structure:
```
Line Index <tabs> Sentence <tabs> Inference Rule Used <tabs> Supporting Line Indexes
```
Note:
* Each part of the line is separated by one or more tabs
* Line Index can be any unused string (e.g. the use of a '.' on line 4)
* Supporting Line Indexes is a comma separated list of previous Line Indexes

That was only three innermost part of the proof, let's look at the rest:

```
proof
Ex Mid sub1
1	not(or(A, not(A)))						Assumption	
2	|-(A, Contradiction)					Ex Mid sub2				1
3	not(A)									Not Intro				2
4	or(A, not(A))							Or Intro Right			3
5	Contradiction							Contradiction Intro		4, 1
done

proof
Ex Mid
1	|-(not(or(A, not(A))), Contradiction)	Ex Mid sub1	
2	not(not(or(A, not(A))))					Not Intro				1
3	or(A, not(A))							Not Elim				2
done

proof
Test Proof
1	or(A, not(A))							Ex Mid
done
```

The proof 'Ex Mid sub1' looks similar except for line 2
```
2	|-(A, Contradiction)					Ex Mid sub2				1
```
Here we pointed to the previous proof 'Ex Mid sub2' as a sub-proof and we also made the assumption of 'A' and needed line 1

You can look at this line like: "If I took line 1 and also assumed 'A', I would create a Contradiction"

Similarly in the proof 'Ex Mid' on line 1
```
1	|-(not(or(A, not(A))), Contradiction)	Ex Mid sub1	
```
We assumed the statement 'not(or(A, not(A)))' and derived a Contradiction.  Since we have shown this already in 'Ex Mid sub1' we use it as a sub-proof.

```
proof
Test Proof
1	or(A, not(A))							Ex Mid
done
```
In this proof we did something slightly different.  We referred to the 'Ex Mid' proof and used it as a lemma.  This is very useful so you don't need to redo your work for different proofs.

For example in another file we can do (Assuming the previous proof in in the same folder in a file named 'Ex Mid.prf'):
```
include ../Rules/F Rules.inf
include Ex Mid.prf

proof
Super Awesome Proof
1	or(and(A, B), not(and(A, B)))					Ex Mid
done
```
FYI: The `include ../Rules/F Rules.inf` is unnecessary a) because we didn't use any rules in it and b) because the next line will automatically include the file anyway.  But it looks nicer this way and there is no reason not to.

For more examples see Examples/Handout 1.prf