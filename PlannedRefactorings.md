 - **Rename**: `rename :: Selector Name -> String -> Refactoring Name`. Returns the new name. *Selected*: Name. *Precheck*: the given name is not the same as the original. *Operation*: All module ASTs are traversed and the Name elements corresponding to the selected name are replaced by Names of the new expression. A new name should be generated for the definition. *Postcheck*: the new name does not cause a problem in any of the rewritten context. *Used semantic queries*: get unique name of occurrence, get all occurrences of unique name, get all names in scope. 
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
 - **Extract binding**: `extractBinding :: Selector Expression -> String -> Refactoring Binding`. *Selection*: An expression that is not a simple identifier. *Operation*: Creates a local function thats body is the selected expression. All local definitions used in the expression will become parameters of the function. Replaces the selected expression with an invocation of the created function, giving all the required arguments. *Postcheck*: The introduced binding does not cause a top-level name collosion. *Further enchancements*: Replace all subexpressions that is identical except the parameters. *Used semantic queries*: get all names in scope. *Note*: extract top level binding is extract binding followed by floating to top level.

```
f a = let b = a + 1 in a * a + b * b
```
Extract `a * a + b * b` as `sqrPlus`
```
f a = let b = a + 1 
          sqrPlus b = a * a + b * b in sqrPlus b
```
 - **Organize imports**: `organizeImports :: Refactoring ()`. *Operation*: Orders imports in import blocks (imports in subsequent lines) alphabetically. Empties all import that is not used, removes all unused names from import specifiers. Removes identical or otherwise redundant imports. *Further enchancements*: Use heuristics to proove that removing imports does not change the set of available and exported type class instances. *Used semantic queries*: get unique name of occurrence, get all occurrences of unique name.
 - **Organize extensions**: `organizeImports :: Refactoring ()`. *Operation*: Removes all unused language extensions and orders them alphabetically. *Used semantic queries*: none. *Note*: need to write a check for usage of each language extension.
 - **Generate type signature**: `generateTypeSignature :: Selector (AnnList Declaration :> Declaration) -> Refactoring (TypeSignature)`. *Operation*: Generates the (most general) type signature for a given binding. The type signature is generated above the binding. *Used semantic queries*: get type of binding.
 - **Generate exports**: `generateExports :: Refactoring (AnnList ExportDecl)`. Generates an export section with an export for each declaration in the module in order. If the export section is present it is removed and re-generated. All constructors of the types are exported. *Used semantic queries*: none.