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
 - Start from this HelloWorld example that greets all subexpressions with maximum respect:

```
module HelloRefactor where

import Language.Haskell.Tools.AST
import Language.Haskell.Tools.AST.Gen
import Language.Haskell.Tools.PrettyPrint
import Language.Haskell.Tools.Refactor
import Language.Haskell.Tools.Refactor.RefactorBase

import SrcLoc

import Control.Reference hiding (element)
import Data.Generics.Uniplate.Data
import Debug.Trace

tryOutHello moduleName sp = tryRefactor (localRefactoring $ helloRefactor (readSrcSpan (toFileName "." moduleName) sp)) moduleName

helloRefactor :: Domain dom => RealSrcSpan -> LocalRefactoring dom
helloRefactor sp = return . (nodesContained sp .- helloExpr)

helloExpr :: Ann Expr dom SrcTemplateStage -> Ann Expr dom SrcTemplateStage
helloExpr e = trace ("\n### Hello: " ++ prettyPrint e) $ e
```

 - Create a simple `Test.hs` file to try out the HelloRefactor:
```
module Test where

f = id
g = id

x = f (f (g 2))
```

 - Try it out. In the result you will see the same module, but each selected subexpression will be greeted.

```
*HelloRefactor> tryOutHello "Test" "6:5-6:16"`
### Hello: 2

### Hello: g

### Hello: g 2

### Hello: (g 2)

### Hello: f

### Hello: f (g 2)

### Hello: (f (g 2))

### Hello: f

### Hello: f (f (g 2))
module Test where

f = id
g = id

x = f (f (g 2))
```


Create the basic transformation
----------------

 - Create a simple helper function to use as view pattern for accessing unannotated AST elements: `e = (^. element)`
 - Match a pattern for function application on a parenthesized expression
 - As a result, create an unqualified `$` operator and wrap it in an `InfixApp`. Use functions from the `Expr` and `Base` modules from `AST.Gen`.
 - As a default case, we should return the expression unchanged. 

Trying this out with our Test.hs should result in a transformed expression:
```
*DollarApp1> tryItOut "Test" "6:5-6:16"
module Test where

f = id
g = id

x = f $ f $ g 2
```

Handling NoImplicitPrelude
-----------------

The programmer may use the `NoImplicitPrelude` extension to explicitely select the definitions that are used from Prelude. In this case the compiler will not found the definition of `$`, so we must import it. Fortunately we can do it with Haskell-tools refactor monad support.

```
{-# LANGUAGE NoImplicitPrelude #-}
module Test2 where

f = id
g = id

x = g (f (g 2))
```

Steps to solve this:
  - Get the unique name of the `$` operator. Since it is a wired-in name, we can get it from wiredInIds: `[dollarName] = map idName $ filter ((dollarIdKey==) . getUnique) wiredInIds`. We also need to import a few modules from GHC to do the trick:

```
import Unique (getUnique)
import Id (idName)
import PrelNames (dollarIdKey)
import PrelInfo (wiredInIds)
```
  - Introduce the `LocalRefactor dom` monad to the type of the transformation (`dom` is the same as the domain of the result).
  - Now we must use the monadic update operator on the reference accessing contained nodes: `nodesContained sp !~ replaceExpr`.
  - Add some constraints on the domain to enable auto-importing: `(HasImportInfo dom, HasModuleInfo dom)`.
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
