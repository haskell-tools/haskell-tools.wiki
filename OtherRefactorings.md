Possible source: [A Catalogue of Functional Refactorings](https://www.cs.kent.ac.uk/projects/refactor-fp/publications/refactoring-draft-catalogue.pdf)

## Unusual refactorings

A few useful code transformation can also be implemented in our system. For example:
 - Automatic code generation
 - Auto-formatting
 - Code transformations that removes unused local bindings.
 - Detection and elimination of memory leaks
 - Code transformation that introduces parallelism to an algorithm.

## Assorted refactorings

- **Introduce parameter**: Adds a parameter to the method, replaces the expression with the parameter, adds the expression as a parameter to all invocation of the method
- **Introduce parameter object**: Creates a datatype to represent all occurrence of the given parameters. Changes the type signature, the patterns of the binding, 
- **Introduce type parameter**
- **Organize definitions**: Organize definitions by minimizing the length of dependencies and upward dependencies.
- **Organize patterns**: Organize pattern matches in a fix order. Order: parameters/fields bound (from first to last), constructor index, values of literals. Ordering should match the default generated version of Ord. Unnecessary patterns are removed.
- **Qualify import**: Transform the import into qualified as a given name, and qualify all occurrence of imported definitions.
- **Add new constructor parameter**: Adds a new parameter to a constructor and adds a variable binding to all patterns where the given constructor is bound.
- **Eta-reduce**: In functions and lambdas
- **Inline**: Removes a definition and replaces its usage with its body (parameters are converted to lambda arguments). Then performs the beta reduction if possible.
- **Normal constructors to record**: Converts all constructors of a type to record format.
- **Export definition**: Adds the selected definition to the exported definitions.

## Complex

- **Introduce Reference/Lens**: A data structure must be selected. Converts the data structure by prepending each record name with an underscore. Adds the TH call to generate references/lenses. Replaces each application of the field to a getter call and each record update with a setter/updater call. Simplifies the result if other reference/lens operations are already present (`(^. x) . start` becomes `(^. x&start)`), or in case of monadic operations needed.

## Transformations of the call chain
- **Introduce Writer**: Converts the parameter that is used to collect arguments into a writer.
- **Introduce State**: Converts a parameter that is used to propagate state into a state monad.
- **Introduce Reader**: Introduces a reader monad to access a given parameter
- **Add restriction**: Adds a restriction to the context of the current function call. Propagates to each caller function. (Zoli)
- **Remove restriction**: Removesa restriction from the context of the current function call. Propagates to each caller function. (Zoli)
- **Propagate parameter through function calls**: ???

## Source code generation
- **Match on**: Generates each function match from a parameter
- **Switch on**: Creats a case expression around an expression

## Simple syntactic operations

- **Convert to do notation**: converts monad operators (`>>`,`>>=`) to do notation
- **Convert to monad operators**: converts do notation to `>>` and `>>=` operators
- **ADT to GADT**: Converts type definition from ADT to GADT format
- **Lambdacase**: Creates a lambda-case expression from a lambda and a case. Inserts the LambdaCase language pragma if needed. 


## Quick fixes

*Question*: how can quick fixes be used for problems that cause lexical/syntactic/semantic errors?

- **To camel case**: Renames the declaration to camel case
- **If to guard**: `yes x y = if a then b else if c then d else e` => `yes x y ; | a = b ; | c = d ; | otherwise = e`
- **To list expression**: `1:2:[]` => `[1,2]` | an expression
- **To string literal**: `['a','b','c']` => `"abc"` | a list expression of char literals
- **To list pattern**: `f (1:2:[]) = 1` => `f [1,2] = 1`
- **To string pattern**: `f ['a','b','c'] = 1` =>`f "abc" = 1`
- **To cons**: `[a] ++ xs` => `a : xs`, but not `ys ++ [a] ++ xs` => `ys ++ a : xs`
- **To string type**: `[Char]` => `String`
- **Lambda to function parameter**: `fun a = \x -> y`  => `fun a x = y`
- **Rotate operators**: `((#) x)` => `(x #)`, `(flip op x)` => ``(`op` x)``
- **Lambda to operator**: `\x y -> x + y` => `(+)`, `\x y -> op y x` => `flip op`, `\x -> x + y` => `(+ y)`, `\x -> op x y` => ``(`op` y)``, `\x -> y + x` => `(y +)`, `\x -> (x +)` => `(+)`
- **Compress lambda**: `\x -> \y -> e` => `\x y -> e`
- **Remove parens**: `(f x) y` => `f x y`, `(Maybe Int) -> a` => `Maybe Int -> a` in expressions and types
- **Remove dollar**: `e $ x` => `e x`
- **Rotate parens**: `(b $ c d) ++ e` => `b (c d) ++ e`
- **Use fold**: `f (x:xs) = negate x + f xs ; f [] = 0` => `f xs = foldr ((+) . negate) 0 xs`, `f [] y = y; f (x:xs) y = f xs $ g x y` => `f xs y = foldl (flip g) y xs`
- **Use map**: `f (x:xs) = x + 1 : f xs ; f [] = []` => `f xs = map (+ 1) xs
- **Use foldM**: `f [] a = return a ; f (x:xs) a = a + x >>= \fax -> f xs fax` => `f xs a = foldM (+) a xs`
- **Remove return**: `do mapM print a; return b` => `mapM_ print a`, `yes = do x <- return y; foo x` => `do let x = y; foo x`
- **data to newtype**: Convert data to newtype when it has only one constructor with only one field
- **Prefix to infix**: Convert the prefix usage of a binary operator to infix usage

Simplify and organize constraints.

# Remove the redundant constraints.
## Trivial
```
f :: (A a, A a) => a
```
->
```
f :: (A a) => a
```
## PreConstraints
```
class B a => A a where ...
f :: (A a, B a) => a
```
->
```
class B a => A a where ...
f :: (A a) => a
```
## InlineTrivial
```
type A a = (B a, C a)
f :: (A a, B a) => a
```
->
```
type A a = (B a, C a)
f :: (A a) => a
```
## Problems
* Constraint families

# Remove the unused constraints
example:
```
f :: (Num a, Show a) => a -> a
f = (*2)
```
->
```
f :: (Num a) => a -> a
f = (*2)
```

# Sorting by any aspect
### questions
* what logical aspect?
* local or global
