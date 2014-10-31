The remaining tasks for making QFeldspar matching the paper (by priority):

1. Adding the Syntactic typeclass for CDSL
2. Adding the second layer (vectors as well as arrays) to QDSL
3. Running the experiment again
4.a Fixing a solution for the overloading of arithmetic operators
4.b Making the code in the paper run with the updated implementation
    (implementing the power function, etc)

The estimated time for the first three (and part of 4.b) is one working week. That is, I would reasonably be able to make the code in the paper run, if overloaded operators are replaced with non-overloaded ones (e.g. [|| 1 * 2 ||] for Integers and [|| 1.1 ** 2.1 ||] for Floats).

However, I cannot estimate a time for 4.a. It should not be hard to hard-code overloading of some operators, but I am unable to give a reasonable estimate, at this moment. The solution that comes to my mind takes 2 to 3 days to implement.

The task of making constants to be evaluated from left-to-right is suspended, for now. 
