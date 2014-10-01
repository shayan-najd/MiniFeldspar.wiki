# Remaining Code Related Tasks
* Adding the support for polymorphism: 
  The normaliser currently does not support polymorphism and this would avoid us deploying the normaliser as an off-the-shelf tool. For example, the 'While' construct in Feldspar is polymorphic and the only way to deal with it in the normaliser is to bake it in the AST (as a separate construct, not a free variable) and duplicate the corresponding normalisation code.
* Adding the support for term-level recursion: 
  Having support for term-level recursion would allow us to discuss benefits of using QDSLs versus normal approaches when it comes to _observable sharing_. Claessen et al and Andy Gill et al both have somewhat non-satisfactory solutions to observable sharing. QDSLs provide a natural solution to the problem.
* Adding support for type-level recursion:
  Having support for type-level recursion would allow us to encode (restricted) ADTs. Currently the normaliser only supports sums and products. Alternatively, we can provide a general support for ADTs with having the normaliser parametric on ADT definitions (sketchy solution).
* Adding support for ADTs

