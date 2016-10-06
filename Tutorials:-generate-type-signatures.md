(You can use this [cheat sheet](https://github.com/haskell-tools/haskell-tools/wiki/CheatSheet))

In this tutorial we will create a complex refactoring and we will use semantic informations for the syntax tree. The refactoring creates the type signatures for a local or top-level definition. If you want to try it out, visit our demo page [haskelltools.org](http://haskelltools.org).

The aim of this tutorial is the handling of semantic informations, so we will just go through the other parts. You will find the complete code [in the repository](https://github.com/haskell-tools/haskell-tools/blob/tutorials/src/refactor/Language/Haskell/Tools/Refactor/GenerateTypeSignature.hs).

First of all create type synonyms for a custom annotation and an annotation list type.
```
type Ann' e dom = Ann e dom SrcTemplateStage
type AnnList' e dom = AnnList e dom SrcTemplateStage
```
The `SrcTemplateStage` means that the syntax tree is prepared for refactoring.

```
type GenerateSignatureDomain dom = ( HasModuleInfo dom, HasImportInfo dom, HasIdInfo dom )
```

With this constraint we declared that the transformation uses semantic information of modules and imports and the typed names. 

We need a wrapping function for our refactoring:
```
generateTypeSignature' :: GenerateSignatureDomain dom => RealSrcSpan -> LocalRefactoring dom
generateTypeSignature' sp = generateTypeSignature (nodesContaining sp) (nodesContaining sp) (getValBindInList sp)
```
The refactoring has a source range parameter and it runs in a LocalRefactor monad. The wrapper uses a more parametrized function `generateTypeSignature` (it will be the main function).
It uses more helper functions. The `nodesContaining` accesses all elements that contain the given source range and the `getValBindInList` selects a binding that contains the given source range inside a list of top-level or local declarations.
```
generateTypeSignature :: GenerateSignatureDomain dom => Simple Traversal (Ann' Module dom) (AnnList' Decl dom) 
                                -- ^ Access for a top-level definition if it is the selected definition
                           -> Simple Traversal (Ann' Module dom) (AnnList' LocalBind dom) 
                                -- ^ Access for a definition list if it contains the selected definition
                           -> (forall d . (Show (d dom SrcTemplateStage), Data (d dom SrcTemplateStage), Typeable d, BindingElem d) 
                                => AnnList' d dom -> Maybe (Ann' ValueBind dom)) 
                                -- ^ Selector for either local or top-level declaration in the definition list
                           -> LocalRefactoring dom
generateTypeSignature topLevelRef localRef vbAccess
  = flip evalStateT False .
     (topLevelRef !~ genTypeSig vbAccess
        <=< localRef !~ genTypeSig vbAccess)
```
We use a state monad with a boolean value in the above code, becase we want to the location of generated type signature be local if its possible.

The interesting function from this definition is the `genTypeSig`. It will create a type signature if the type signature doesn't exist. It is used for both on top level and local binding lists.
```
genTypeSig :: (GenerateSignatureDomain dom, BindingElem d) => (AnnList' d dom -> Maybe (Ann' ValueBind dom))  
                -> AnnList' d dom -> StateT Bool (LocalRefactor dom) (AnnList' d dom)
genTypeSig vbAccess ls 
  | Just vb <- vbAccess ls 
  , not (typeSignatureAlreadyExist ls vb)
    = do ...
  | otherwise = return ls
```
In the 'good' case we let a binding name and a helper which identify a binding.
Actually it is a usage of semantic information. The `semanticsId` is the method of `HasIdInfo` and give a GHC Id.
```
         let id = getBindingName vb
             isTheBind (Just ((^.element) -> decl)) 
               = isBinding decl && map semanticsId (decl ^? bindName) == map semanticsId (vb ^? bindingName)
             isTheBind _ = False
```
If we generated the signature is already(in local) there, we don't do anything.
```
         alreadyGenerated <- get
         if alreadyGenerated 
           then return ls
```
If it isn't, we generate a type signature from GHC Id with GHC utilites (`getName` and `idType`).
```
           else do put True
                   typeSig <- lift $ generateTSFor (getName id) (idType id)
                   return $ insertWhere (wrapperAnn $ createTypeSig typeSig) (const True) isTheBind ls
```
Where the `generateTSFor` build up a representation of the type signature.
```
generateTSFor :: GenerateSignatureDomain dom => GHC.Name -> GHC.Type -> LocalRefactor dom (Ann' TypeSignature dom)
generateTSFor n t = mkTypeSignature (mkUnqualName' n) <$> generateTypeFor (-1) (dropForAlls t)
```
The `mkTypeSignature` and `mkUnqualName` are annotated ast element builders (from [haskell-tools-ast-gen package](https://github.com/haskell-tools/haskell-tools/tree/master/src/ast-gen)) and `generateTypeFor ` generates the source-level type for a GHC internal type. `generateTypeFor :: GenerateSignatureDomain dom => Int -> GHC.Type -> LocalRefactor dom (Ann' AST.Type dom)`


I missed some functions, these can be found in repository [here](https://github.com/haskell-tools/haskell-tools/blob/tutorials/src/refactor/Language/Haskell/Tools/Refactor/GenerateTypeSignature.hs).


I hope we helped to start in this refactoring framework. If you have any question or idea please let us known. We are available. :)

