Assume the following:
 
> import qualified Language.Haskell.TH.Syntax as TH

> type THExp a = TH.Q (TH.TExp a)

Also assume `ErrM a` is a "correct" monadic implementation of `Either String a`. (`fail` in the default implementation of `Either` monad in `Prelude`, calls `error` rather than returning `Left errorMessage`) 
 
We have two designs one based on ADTs and another based on GADTs:

* ADT based design is as follows:

  > data Env = 
  >
  >       Emp
  >
  >     | Cons TH.Name Typ Env
  >
  > data Typ =
  > 
  >       Int 
  >
  >     | Arr Typ Typ 
  >
  >     | ...

  QuickDSL is `(Exp , translate :: THExp t -> Env -> ErrM Exp , normalise :: Exp -> Exp)`   

* GADT based design is as follows:

  > data Env g where
  >   Emp  :: Env () 
  >   Cons :: TH.Name -> Typ a -> Env g -> Env (a , g)    
  >
  > data Typ a where
  >   Int :: Typ Int
  >   Arr :: Typ a -> Typ b -> Typ (a -> b)
  >   ...
  
  QuickDSL is `(Exp g t , translate :: THExp t -> Env g -> ErrM (Exp g t) , normalise :: Exp g t -> Exp g t)`
 