The following tests and operations must be done before each 

 1. Bump the version.
 1. Update CHANGELOG.MD
 1. Update the demo webpage if needed.
 1. Run automatic refactorings on the project (`ProjectOrganizeImports`, `ProjectOrganizeExtensions`). Resolve all GHC warnings.
 1. Run the unit tests with `stack test`
 1. Check that the CI servers also correctly run the tests. Check the result of the last nightly run.
 1. Check that the project can be built with latest stackage snapshot.
 1. Try out the Atom integration. Check if it correctly integrates with the server.
 1. Run the stack test (approx. 1 day to run): `stack exec -- ht-test-stackage --no-retest --snapshot <last-snapshot> -r <output-file> <input-file>`

    - `<last-snapshot>` should be the id of the last stackage snapshot.
    - `<input-file>` should be a text file containing the names and versions of the packages in the latest stackage snapshot.
    - the results will be written out into the `results.txt` file
    - After the tests finished you should diff the result with the previous one to see if something is gone wrong
    - Format the results as a list of `package-version;result[;issue-num]`

 1. Run `stack sdist`. Upload every zip file to [hackage](http://hackage.haskell.org/)
 1. Refresh the demo
     - Demo server has not too much space, so use `cabal install haskell-tools-demo` instead of stack install.
     - If new Haskell Platform needs to be installed you should remove the old one entirely.
 1. Create a new release on github
 1. Release new editor version(s).

## Testing the latest masters

 - For Haskell-tools it is easy. Just clone the repository and install it as described in the [install instructions](https://github.com/haskell-tools/haskell-tools/blob/master/documentation/installation.md#installation-last-build).
 -  For the Atom integration use the command `apm develop haskell-tools`. This will clone and install the atom integration for developer mode. You can use `atom -d` to run atom in development mode. This way it will not interfere with your normal atom environment.
