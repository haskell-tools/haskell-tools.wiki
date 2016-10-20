## How does a refactoring look like?

One important decision when writing a refactoring is whether we want to refactor elements in a selection or we want to refactor a whole module, package or project.

If you would like to try out what you learned here, do [this tutorial](https://github.com/haskell-tools/haskell-tools/wiki/HaskellExchange2016).

### How to acces the part of a large AST?

### What are these AST elements?

 - The types of these elements are here...
 - We have optional and list elements...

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

## Advanced topics

### References to access parts of the AST

### Automatically import used definitions