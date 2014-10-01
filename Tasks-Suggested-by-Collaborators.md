## Table

> Phil:
> Following up on The Table.   
> A three-row table will not look impressive. We need at least five rows, preferably more. 
> One possibility is to split row (2) into two rows again.  Any other suggestions? 
> For FFT, the original Feldspar implementation is much slower than ours because it loses sharing. 
> But we were expecting the other two rows to have identical runtimes to ours for the final target code. 
> Why do they not?


***
## Free Tools Provided for EDSLs

> Shayan: it would be great if you could share your view on possibly what other "free" things we can (or cannot) provide. 

* Free Term Generators

  > Phil: If we provide QuickCheck definitions to generate typed terms, then the user can compare the result of an evaluator (provided by us---all they provide is the 'a' argument to constants) and a generator (provided by the user). A quick and easy way for users to confirm that the generator for their DSL is correct!

* Free Ad-Hoc Polymorphism
   As discussed in the related note.

* Free Desugaring Transformations
   As discussed in the related note.

***

## Simplification of the tool

***