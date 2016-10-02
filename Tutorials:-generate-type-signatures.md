In this tutorial we will create a complex refactoring and we will use semantic informations for it. The refactor is the generate type signatures. If you doesn't known what doing this refactor please visit our demo page [haskelltools.org](http://haskelltools.org) and get to known and try it.

I will not explain and describe everything, the aim of this tutorial is the handling of semantic informations. You will find the complete code in the repository [here](https://github.com/haskell-tools/haskell-tools/blob/tutorials/src/refactor/Language/Haskell/Tools/Refactor/GenerateTypeSignature.hs).

First of all let more type synonyms for easy typing.
```
type Ann' e dom = Ann e dom SrcTemplateStage
type AnnList' e dom = AnnList e dom SrcTemplateStage
```
A custom Annotation and Annotation list type in `SrcTemplateStage`. The `SrcTemplateStage` means the used semantic informations are hail from a late compliling stage.
```
type GenerateSignatureDomain dom = ( Domain dom, HasIdInfo dom, HasImportInfo dom )
```
And we have a general Constraint for our refactoring. In this context we claimed that we need some `Id` and import entity information from the GHC database.

Naturally we need a wrapping function for our refactoring
```
generateTypeSignature' :: GenerateSignatureDomain dom => RealSrcSpan -> LocalRefactoring dom
generateTypeSignature' sp = generateTypeSignature (nodesContaining sp) (nodesContaining sp) (getValBindInList sp)
```
The refactoring has a source information parameter and it run in a LocalRefactoring monad. The wrapper uses a more parametrized function `generateTypeSignature`(it will be the substantial function).
It uses more helper functions. The `nodesContaining` accesses all elements that contain the given source range and the `getValBindInList` give a unequivocal value binding in a source range. In this case the `getValBindInList sp` a function(which map from an annotation list to an optional ValueBinding) so we have a high order function.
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
The interesting function from this definition is the `genTypeSig`. It will create a type signature if the value binding is realy unequivocal and if the type signature is doesn't exist.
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
If we generated the signature already in local we done.
```
         alreadyGenerated <- get
         if alreadyGenerated 
           then return ls
```
If aren't we generate a type signature from GHC Id with GHC utilites (`getName` and `idType`).
```
           else do put True
                   typeSig <- lift $ generateTSFor (getName id) (idType id)
                   return $ insertWhere (wrapperAnn $ createTypeSig typeSig) (const True) isTheBind ls
```

I missed some functions, these can be found in repository [here](https://github.com/haskell-tools/haskell-tools/blob/tutorials/src/refactor/Language/Haskell/Tools/Refactor/GenerateTypeSignature.hs).


I hope we helped to start in this refactoring framework. If you have any question or idea please let us known. We are available. :)

