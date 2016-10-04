Workshop example
===============

The task is to create a refactoring that replaces the selected function application using the dollar operator.

```
x = f (g 1)
x2 = f (f (g 2))
```
when the whole right-hand sides are selected will be
```
x = f $ g 1
x2 = f $ f $ g 2
```

Preparation
-----------------

 - Install haskell-tools-refactor with cabal
 - Create a new module for a refactoring.
 - We will need the following modules from Haskell-tools

```
import Language.Haskell.Tools.AST
import Language.Haskell.Tools.AST.Gen
import Language.Haskell.Tools.AST.PrettyPrint
import Language.Haskell.Tools.Refactor
import Language.Haskell.Tools.Refactor.RefactorBase
```

 - And also a few modules from GHC:

```
import GHC
import Id as GHC
import SrcLoc
import PrelNames
import Outputable
import BasicTypes as GHC
import MkId as GHC
```

 - And some common utility modules:

```
import Control.Reference hiding (element)
import Data.Generics.Uniplate.Data
```

Start from this HelloWorld example that greets all subexpressions:

```
tryOutHello moduleName sp = tryRefactor (localRefactoring $ helloRefactor (readSrcSpan (toFileName "." moduleName) sp)) moduleName

helloRefactor :: Domain dom => RealSrcSpan -> LocalRefactoring dom
helloRefactor sp = return . (nodesContained sp .- helloExpr)

helloExpr :: Ann Expr dom SrcTemplateStage -> Ann Expr dom SrcTemplateStage
helloExpr e = trace ("\n### Hello: " ++ prettyPrint e) $ e
```

**TODO: usage**

Basic transform
----------------

 - Replace function application on a parenthesized expression with the use of the `$` operator.
 - Replace every occurrence of this pattern in the selection.


Handling `NoImplicitPrelude`
-----------------

The programmer may use the `NoImplicitPrelude` extension to explicitely select the definitions that are used from Prelude. In this case the compiler will not found the definition of `$`, so we must import it. Fortunately we can do it with Haskell-tools refactor monad support.

```
{-# LANGUAGE NoImplicitPrelude #-}
module Test where

import Prelude ((+))

import A

x = f (g 1)
x2 = f (f (g 2))
```

Steps to solve this:
  - Introduce the LocalRefactor monad to the transformation.
  - Use `referenceOperator` monadic function to insert an operator and make sure that it is imported.


Transforming part of an infix expression
--------------------------------------------

When the function application is part of an infix expression, introducing the dollar operator changes the meaning of the expression (`f (g 3) + 3` is not the same as `f $ g 3 + 3`).

To solve this problem, we must
 - Introduce a state monad to the transformation, storing a list of source ranges (`SrcSpan`s).
 - When transforming `f (g 3)` store the location of the function or the argument to be able to identify the generated expression later.
 - After the transformation, run a second pass. We have to check infix expressions. If we find one, we should put each side into parentheses if they were transformed (if they are in the state).

Checking for another similar operator
---------------------------------------

If a different operator with 0 precedence is used inside the function argument (and it is not left-associative), in the result there will be a conflict between the two operators.

```
($$) :: (a -> b) -> a -> b
f $$ a = f a

infixl 0 $$

x5 = f (g $$ 1)
```

  - In case when there is an infix expression inside the parentheses, we first check that it has greater precedence than `$`.
  - To do this we must access the fixity of the operator. Missing fixity might mean locally defined operator, so we must also stop the refactoring in that case.


Finishing touches
--------------------

Use scope information to check that `$` is not shadowed by a local definition.
