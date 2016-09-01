
 - **Move**: `move :: Selector Declaration -> ModuleName -> Refactoring ()`. *Selected*: Top-level declaration. *Precheck*: The module is not the same as the original module. *Operation*: The declaration is moved into a different module. The declaration will be imported from the new containing module where it is used. This may cause creation or emptying of imports. *Postcheck*: No circular dependency is caused by the added imports. No name clash is caused by moving the given declaration. *Used semantic queries*: get unique name of a declaration, get all occurrences of unique name, get imported definitions, get all names in top level scope. 
 - **Move argument forward/backward**: `moveArgument :: Direction -> Selector Pattern -> Refactoring ()`. *Selected*: A pattern that is an argument of a binding. The direction cannot be Forward in case of the first argument, and Backward in the case of the last argument. *Operation*: The corresponding type signature is transformed. The arguments in all matches are swapped. In each use of the binding, the arguments are swapped. If not all arguments are explicitely present, eta-conversion may be necessary and it may be possible that lambda expressions must be generated. *Further enchancements*: The transformation can be performed by selecting a part of the type signature. Extend the transformation to lambda expressions. *Used semantic queries*: get unique name of a declaration, get all occurrences of unique name

```
f a b = (a,b)
g = map (f 3) [1,2,3]
```
```
f b a = (a,b)
g = map (\x -> f x 3) [1,2,3]
```

 - **Float local bindings**: `floatBinding :: Selector Binding -> Refactoring ()`. *Selection*: A top-level binding, or local binding in a let or where clause. *Operation*: Moves the local binding into the given scope. Only those scopes can be selected where all the uses of the binding are in scope. If the floated definition now needs an existential type signature, it should be generated. *Postcheck*: No name collosion arise in the scope where the binding is moved to. *Used semantic queries*: get all names in scope, expression types
 - **Organize extensions**: `organizeImports :: Refactoring ()`. *Operation*: Removes all unused language extensions and orders them alphabetically. *Used semantic queries*: none. *Note*: need to write a check for usage of each language extension.