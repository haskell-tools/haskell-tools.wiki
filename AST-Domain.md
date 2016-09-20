We annotate our AST representation with both syntactic and semantic information to make refactoring possible. The collection of the semantic informations added to a given AST is the domain of the AST. The domain decides which AST elements have semantic annotation and what will be the type of these annotations.

The domain of an AST depends on how far GHC can progress with the compilation of the module. If the module is type-correct, its domain will be `IdDom`, if it can be renamed but it is not type correct, its domain will be `Dom Name`, if the module can be parsed but cannot be renamed, the domain will be `Dom RdrName`.

All the semantic information datatypes can be found in the [`SemaInfoTypes` module](https://github.com/haskell-tools/haskell-tools/blob/master/src/ast/Language/Haskell/Tools/AST/SemaInfoTypes.hs)

Common semantic information:
  - Names (`QualifiedName` AST element): `NameInfo`. It contains the GHC representation of a name and the names that are in scope of that AST element. It also has a flag to decide if the name was defined at that place or elsewhere.
  - Expressions (`Expr` AST element): `ScopeInfo`. It contains the names that are in scope for that expression.
  - Imports (`ImportDecl` AST element): `ImportInfo`. It contains the GHC representation of the module that is imported. All the names that could be imported, and all the names that are actually imported.
  - Module (`Module` AST element): `ModuleInfo`. Contains the module name, a flag to mark `.hs-boot` modules, and all the implicitely imported definitions.
  - Record wildcards (`FieldWildcard` AST element): `ImplicitFieldInfo`. Contains the fields that will be modified or accessed implicitely by the wildcard pattern.
