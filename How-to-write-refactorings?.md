## How does a refactoring look like?

Refactorings in Haskell-tools are monadic functions that take a syntax tree (AST) and return a modified version of that tree. The framework guarantees that only the source code of the changed syntax tree elements will be modified, so formatting and comments will not be lost.

One important decision when writing a refactoring is whether we want to refactor elements in a selection or we want to refactor a whole module, package or project.

If you would like to try out what you learned here, do [this tutorial](https://github.com/haskell-tools/haskell-tools/wiki/HaskellExchange2016).

### How to acces the part of a large AST?

When you try to create a refactoring, most likely you only want to change small parts of the AST. To access them you have two options.

If you want to change AST fragments that are located at a particular place in the AST and not on a very deep level, you can use references to access that part.

For example, to replace data type definitions with newtype definitions wherever possible, you can use the `modDecl & annList` reference, that accesses each declaration in the module. See the whole source code of the transformation [here](https://github.com/haskell-tools/haskell-tools/blob/master/src/refactor/Language/Haskell/Tools/Refactor/Predefined/DataToNewtype.hs).

[The API documentation for the complete list of references](https://haskell-tools.github.io/api-documentation-improvements/api/haskell-tools-ast-0.2.0.0/Language-Haskell-Tools-AST-References.html)

[Check out the reference tutorial](https://github.com/nboldi/references/wiki/References-Tutorial)


On the other hand, if the AST elements you want to change can be found at multiple levels of the AST, it would be inconvenient to select each possible location with references. In these cases you can use generics to select all possible location where an AST element of a given type can appear.

For example, replace an if statement on the right-hand side of a binding with a function guard. The problem is that bindings can be local, so they can appear on different levels of the AST. But we can use the generic reference `nodesContaining sp` that selects the AST elements that contain the current selection. If we apply a function to that reference that has `ValueBind dom -> ValueBind dom` type, it will select all bindings contain the current selection. By checking the right-hand sides of these bindings, we can check to which one can be the subject of the refactoring. See the whole source code of the transformation [here](https://github.com/haskell-tools/haskell-tools/blob/master/src/refactor/Language/Haskell/Tools/Refactor/Predefined/IfToGuards.hs).

 - `biplateRef` is the most general way to use generics, it is a reference for all elements contained in an AST node.
 - `nodesContaining` gets all the nodes that contain a given selection
 - `nodesContained` gets all the nodes that are contained in a given selection

### What are these AST elements?

The Haskell syntax tree is quite complex with all the language features and extensions. We grouped the AST elements into groups based on which part of the language they are related to. You can find these categories in different parts of the framework, at both representation, transformation, generation and pattern matching of elements. The groups are: 

 - Modules (module heads, exports, imports, file- and module-level pragmas),  
 - Declarations (top-level declarations, like types and classes)
 - Bindings (function and value bindings, pattern matching)
 - Types (user types, contexts)
 - Kinds (including promoted kinds)
 - Expressions (simple expressions, pattern matching, arrow-commands)
 - Statements (do-notation, list comprehensions)
 - Patterns (simple patterns, record field matching)
 - Names (normal names and operators, qualified names and their parts)

[The complete list of the different types of AST elements](https://haskell-tools.github.io/api-documentation-improvements/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-ElementTypes.html)

### How to pattern match on elements?

You can use the pattern synonyms we provide to pattern match on different AST elements. For example if you want to transform infix expressions, you can pattern match on `InfixApp rhs operator lhs`.

Check out pattern synonyms for different elements here: [names and keywords](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Match-Base.html), [literals](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Match-Literals.html), [types](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Match-Types.html) and [kinds](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Match-Kinds.html), [expressions](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Match-Exprs.html) and [statements (do notation, list comprehensions)](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Match-Stmts.html), [patterns](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Match-Patterns.html), [function and value bindings](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Match-Binds.html), [declarations (type/class defs)](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Match-Decls.html), [modules (with imports, exports)](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Match-Modules.html)

### Generating parts of the AST

Each function that generates an AST element has the  defined above to generate parts of the AST. So if you have `lhs` and `rhs` expressions, and `operator`, you can construct an infix expression with `mkInfixApp rhs operator lhs`.

Check out generator functions for different elements here: [names and keywords](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Base.html), [literals](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Literals.html), [types](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Types.html) and [kinds](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Kinds.html), [expressions](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Exprs.html) and [statements (do notation, list comprehensions)](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Stmts.html), [patterns](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Patterns.html), [function and value bindings](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Binds.html), [declarations (type/class defs)](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Decls.html), [modules (with imports, exports)](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Modules.html)

### How to check semantic constraints?

Semantic information is stored in the AST nodes. The semantic information we currently have:

 - The unique name for `QualifiedName` elements.
 - An `isDefined` flag that tells if the current occurrence of a name defines the meaning of that name for `QualifiedName` elements.
 - The list of definitions that are in scope for `QualifiedName` elements and `Expr` elements.
 - The name of the imported module for `ImportDefinition` elements.
 - The list of actually imported definition for `ImportDefinition` elements.
 - The list of possibly imported definition for `ImportDefinition` elements (not considering hiding or explicit import).
 - The module name is available for `Module` elements.
 - A `defIsBootModule` flag that tells if a module is a hs-boot module is available for `Module` elements.
 - A list of implicitely imported names (Prelude) is available for `Module` elements.
 - A list of fields and associated values is available for `FieldWildcard` elements.

### How to run the generated refactoring?

## Advanced topics: Where to go now?

### How to add monadic effects to the transformation?

### How to import the definitions that I generate?