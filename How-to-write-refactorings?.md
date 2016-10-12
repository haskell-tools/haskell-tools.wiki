One important decision when writing a refactoring is whether we want to refactor elements in a selection or we want to refactor a whole module, package or project.

If you would like to try out what you learned here, do [this tutorial](https://github.com/haskell-tools/haskell-tools/wiki/HaskellExchange2016).

### Accessing the parts of the AST we want to refactor

### Pattern matching on AST elements

You can use the pattern synonyms we provide to pattern match on different AST elements. For example if you want to transform infix expressions, you can pattern match on `InfixApp rhs operator lhs`.

Check out pattern synonyms for different elements here: [names and keywords](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Base.html), [literals](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Literals.html), [types](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Types.html) and [kinds](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Kinds.html), [expressions](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Exprs.html) and [statements (do notation, list comprehensions)](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Stmts.html), [patterns](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Patterns.html), [function and value bindings](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Binds.html), [declarations (type/class defs)](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Decls.html), [modules (with imports, exports)](https://haskell-tools.github.io/api/haskell-tools-ast-gen-0.2.0.0/Language-Haskell-Tools-AST-Gen-Modules.html)

### Generating parts of the AST

You can also use the patterns defined above to generate parts of the AST. So if you have `lhs` and `rhs` expressions, and `operator`, you can construct an infix expression with `InfixApp rhs operator lhs`.

### Getting semantic information

### Running the refactoring

## Advanced topics

### References to access parts of the AST

### Automatically import used definitions