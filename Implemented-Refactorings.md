Organize Imports
-----------------

 - Sort the imports in alphabetical order
 - If there is a list of explicitly imported members, filter out the elements in the list that are not actually used
 - If there is a list of the constructors used from a type, filter out the elements in the list that are not actually used
 - If no definitions are used from an import, explicitely declare that. _Possible extension: If there are less than 3 definitions used from an import, explicitly declare them._
 - If there is an import that does not actually import a declaration and the same module is imported by another import, than it should be removed. _Possible extension: Also remove a module if no definitions are used and it exports no type class instances._
