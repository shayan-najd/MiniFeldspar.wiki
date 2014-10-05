## Question

[Phil:]
I expect that one of the issues in the design is how we treat the constants that specify the QDSL. For instance, do we expect users to write

`   [|| while (\i -> i < n) (\(i,f) -> (i+1, i*f)) (0,1) ||]`

 `or `

   `[|| $while (\i -> i < n) (\(i,f) -> (i+1, i*f)) (0,1) ||]`

## Answer

[Shayan:] 
Before I answer, let us identify two classes of built-in constructs: 

a. the one built into QuickDSL (i.e. "( , )" for pairs, Left, Right, and "()")

b. the domain-specific constructs which are built into the back-end of a specific QDSL (e.g. "While"). 

We also have user defined functions like `myPair = [|| \ x -> (x , x) ||]`.

The (a) constructs should always be written without "$$".

Then we have the following choices and they are all *compatible* with the minimal design discussed earlier:

1. built-in constructs (b) are written without "$$"

   user defined functions are written with "$$"

2. built-in constructs (b) are written with "$$"

   user defined functions are written with "$$"

3. built-in constructs (b) are written without "$$"

   user defined functions are written without "$$"
  
Out of these, (3) seems impossible in the existing implementation of Template Haskell (it requires kind of pre-processing), (2) seems overkill since the code would look ugly (full of "$$"s), (1) looks good to me (my current implementation follows (1)). 

## Conclusion

[Phil and Shayan:]
We will follow (1), until we find a simple solution to do (3) in Template Haskell.