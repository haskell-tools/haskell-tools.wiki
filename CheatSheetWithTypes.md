## References

 * `element`: Get the unannotated version of an AST node. Use it to access child nodes.
```
element :: Lens (Ann e d s) (Ann e d s) (e d s) (e d s)
```
 * `semantics`: Get the semantic information corresponding to an AST node.
```
semantics :: Simple Lens (Ann elem dom stage) (SemanticInfo dom elem)
```
 * `annotation`: Get both semantic and source information corresponding to an AST node.
```
annotation :: Lens (Ann e d s) (Ann e d s) (NodeInfo (SemanticInfo d e)
                   (SpanInfo s)) (NodeInfo (SemanticInfo d e) (SpanInfo s))
```
 * References from AST: accessing child nodes of unannotated AST elements

### Generics

 * `biplateRef`: Accesses all elements that are contained in an element.
```
biplateRef :: Biplate a b => Simple Traversal a b
```
 * `nodesContained`: Accesses all elements that are inside a given source range.
```
nodesContained :: ( HasRange (inner dom stage)
                  , Biplate (node dom stage) (inner dom stage)
                  , SourceInfo stage)
               => RealSrcSpan -> Simple Traversal (node dom stage) (inner dom stage)
```
 * `nodesContaining`: Accesses all elements that contain the given source range.
```
nodesContaining :: ( HasRange (inner dom stage)
                   , Biplate (node dom stage) (inner dom stage)
                   , SourceInfo stage)
                => RealSrcSpan -> Simple Traversal (node dom stage) (inner dom stage)
```

## Analyze and create AST

 * `semantics*`: Getters for different semantic information. For example `semanticsFixity` gets the fixity of a name if it is present.
 * `mk*`: Generator functions for AST elements. They generate AST parst that have default formatting. They take annotated child elements and create an annotataed parent element.

### Working with children that have multiplicity
 * `filterList`: Removes child elements that doesn't satisfy the given condition.
```
filterList :: (Ann e dom SrcTemplateStage -> Bool)
           -> AnnList e dom SrcTemplateStage
           -> AnnList e dom SrcTemplateStage
```
 * `replaceList`: Replaces the child elements and uses the most common separator for the new elements.
```
replaceList :: [Ann e dom SrcTemplateStage]
            -> AnnList e dom SrcTemplateStage
            -> AnnList e dom SrcTemplateStage
```
 * `insertWhere`: Inserts an element into the list of AST child elements. Controlled by two conditions, one for the preceding one for the succeding element. Inserts when both met.
```
insertWhere :: Ann e dom SrcTemplateStage
            -> (Maybe (Ann e dom SrcTemplateStage) -> Bool) 
```

## Operations in the LocalRefactoring context

 * `referenceName`: Creates a name AST node and imports its definition if necessary.
```
referenceName :: HasImportInfo dom
              => GHC.Name
              -> LocalRefactor dom (Ann Language.Haskell.Tools.AST.Name dom SrcTemplateStage)
```
 * `referenceOperator`: Creates an operator AST node and imports its definition if necessary.
```
referenceOperator :: HasImportInfo dom
                  => GHC.Name
                  -> LocalRefactor dom (Ann Operator dom SrcTemplateStage)
```

# Validation

 * `nameValid`: Check if a given name is syntactically valid for a type of definition.
```
nameValid :: NameClass -> String -> Bool
```
 * `validModuleName`: Check if a given name is syntactically  valid for a module.
```
validModuleName :: String -> Bool
```