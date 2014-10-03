Arguments in favour of GADTs:

1. The existing implementation uses GADTs, and there are time and effort costs in changing it. 
2. The normalisation process uses types (in eta-expansion for example) and the representation should carry types (even for subterms).
3. The normalisation process needs the input terms to be well-typed otherwise there is no guarantee of its termination
4. If we identify three categories of developers: (i) people like us who develop QuickDSL, (ii) people like Ryan Newton who develop QDSLs, and (iii) domain experts, like Ericsson programmers, who use the QDSLs; many of developers in category (ii) use GADTs in their existing back-end and prefer GADTs for their new implementation. If we want our tool to be useful for the existing EDSL back-ends we should provide GADT representation. If we want our tool to be attractive for people who are going to start developing QDSLs, then it is better to use GADTs.
5. Related to (4), in our specific experiment, we had to use GADTs, since our back-end is MiniFeldspar which is in GADT.
6. By using GADT representation, we guarantee that any transformations (e.g. normalisation) on terms (which are represented by GADT) respects types and scoping rules.
7. I am sure other issues would arise by taking the ADT design, but we will not know (hard and even impossible to foresee) the exact problems with that design, unless we actually implement it.

Arguments Against GADTs:

1. Complexity of the implementation of the translation function
   Shayan's Counter-Argument: the complexity is easily abstracted away, by providing a single function.
                              Category (ii) and category (iii) users are not exposed at all to the
                              complexity of translation. The function is written once (it is already
                              written in QuickDSL) and reused easily.
