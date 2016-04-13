## Refactoring Tool

- [Implemented Refactorings](Implemented-Refactorings)
- [Planned refactorings](PlannedRefactorings)
- [Other possible refactorings](OtherRefactorings)
- [Annotation handling](AnnotationHandling)
- Known unsupported features
  - macro usage
  - Template Haskell Splices
  - NoImplicitPrelude (if something must be imported from prelude) or explicit Prelude import

## Planning

 - Sprint 1: Converting GHC AST to own AST
 - Sprint 2: Annotation handling (removal and adding of elements), pretty printing
 - Sprint 2/A: Generate exports refactoring.
 - Sprint 3: Semantic queries (get unique name, get occurrences, get names in scope, get declaration type)
 - Sprint 4: Implement refactorings.
 