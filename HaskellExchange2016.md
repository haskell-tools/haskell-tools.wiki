Workshop example
===============

First part
----------------

 - Create a new module for a refactoring.
 - Replace function application on a parenthesized expression with the use of the `$` operator.
 - Replace every occurrence of this pattern in the selection.

```
module Test where

x = f (g 1)
x2 = f (f (g 2))
```

Second part
---------------

Problem:
```
x3 = f (g 3) + 3
x4 = 3 + f (g 4)
```

Solution: 
 - Introduce a state monad to the transformation.
 - When transforming `f (g 3)` store the location of the function or the argument to be able to identify the expressions we generated.
 - After the transformation, run a second pass. We have to check infix expressions. If we find one, we should put each side into parentheses if they were transformed.

Third part
-------------

Problem:
```
($$) :: (a -> b) -> a -> b
f $$ a = f a

infixl 0 $$

x5 = f (g $$ 1)
```

Solution:
  - In case when there is an infix expression inside the parentheses, we first check that it has greater precedence than `$`.


Fourth part
-----------------

Problem:
```
{-# LANGUAGE NoImplicitPrelude #-}
module Test where

import Prelude ((+))

import A

x = f (g 1)
x2 = f (f (g 2))
```

Solution:
  - Introduce the LocalRefactor monad to the transformation.
  - Use `referenceOperator` to insert an operator and make sure that it is in scope.
