(You can use this [cheat sheet](https://github.com/haskell-tools/haskell-tools/wiki/CheatSheet))

In this tutorial we will create a simple refactoring that transform each suitable data definition into newtype definitions. A type definition can be transformed if it has exactly one constructor that has exactly one field. This transformation does not change the semantics of the program, but may improve its performance.

## Preparations

First create a new module for our refactoring. Lets place it next to the ones that are already implemented and call it `Language.Haskell.Tools.Refactor.DataToNewtype`.

From Haskell-Tools import the AST representation, the code generation and the utility modules for refactoring:

```
import Language.Haskell.Tools.AST
import Language.Haskell.Tools.AST.Gen
import Language.Haskell.Tools.Refactor.RefactorBase
```

## Entry point

Now create the main entry point of the refactoring. The refactoring only affects one module, so it will be a local refactoring(That means, the target of refactoring is only a Module). So its signature will be the following: `dataToNewtype :: Domain dom => LocalRefactoring dom`. The [`dom` parameter](https://github.com/haskell-tools/haskell-tools/wiki/AST-Domain) is not important now. A local refactoring is a monadic function that transforms a module(Annotated version of a Module that means `Ann moduleInfo module`). So we can pattern-match on the module, get all the declarations and map the `changeDeclaration` on each one.

```
dataToNewtype (Ann mi mod@(Module { _modDecl = AnnList li ls })) 
  = return (Ann mi mod { _modDecl = AnnList li (map dataToNewtype' ls) })

```
Naturally the list of declarations(`_modDecl`) is also an annotated element in AST that is called `AnnList`.

The constructors and fields used here are part of the representation in the [ast package](https://github.com/haskell-tools/haskell-tools/tree/master/src/ast/Language/Haskell/Tools/AST)

## Transform declarations

The function that transforms bindings is a simple one, it transforms one declaration it is a suitable one into a newtype: `dataToNewtype' :: Ann Decl dom SrcTemplateStage -> Ann Decl dom SrcTemplateStage`

We pattern match on the AST to find out if it is a data definition, and then use a guard to only transform suitable data definitions:

```
dataToNewtype' (Ann a dd@(DataDecl {})) 
  | annLength (_declCons dd) == 1 
      && (annLength $ _conDeclArgs $ _element $ head $ _annListElems $ _declCons dd) == 1
  = Ann a dd{ _declNewtype = mkNewtypeKeyword }
```
The `_declCons` gets a list of constructors. Actually this list is also annotated. `annLength` is a simple length on `AnnList`.
The `_annListElems` gets the list of annotated AST elements from the annotated list, and `element` gets a normal element from the annotated element.

For each other declaration we use a default case that does not change the code:

```
dataToNewtype' decl = decl
```


## Try the new refactoring

To try out our new refactoring we first need to import a few elements for a wrapper method:
```
import Language.Haskell.Tools.Refactor
```

Now the last thing to do is to create a simple wrapper for our refactoring and try it out:

```
tryItOut :: String -> IO ()
tryItOut fileNameOfModule = tryRefactor (localRefactoring dataToNewtype) fileNameOfModule
```

Here, [`localRefactoring`](https://github.com/haskell-tools/haskell-tools/blob/master/src/refactor/Language/Haskell/Tools/Refactor/RefactorBase.hs) takes a refactoring that is defined on one module and makes it possible to use it on a whole project.

After that evaluating `tryItOut "Test" will perform the transformation, and print the result:
```
module Test where

data A = A Int
```
```
module Test where

newtype A = A Int
```

