The following tests and operations must be done before each 

 - Bump the version.
 - Update CHANGELOG.MD
 - Run automatic refactorings on the project (`ProjectOrganizeImports`, `ProjectOrganizeExtensions`). Resolve all GHC warnings.
 - Run the unit tests with `stack test`
 - Check that the CI servers also correctly run the tests. Check the result of the last nightly run.
 - Check that the project can be built with latest stackage snapshot.
 - Try out the Atom integration. Check if it correctly integrates with the server.
 - Run the stack test (approx. 1 day to run): `stack exec -- ht-test-stackage --no-retest --snapshot <last-snapshot> -r <output-file> <input-file>`
   - `<last-snapshot>` should be the id of the last stackage snapshot.
   - `<input-file>` should be a text file containing the names and versions of the packages in the latest stackage snapshot.
   - the results will be written out into the `results.txt` file
   - After the tests finished you should diff the result with the previous one to see if something is gone wrong
   - Format the results as a list of `package-version;result[;issue-num]`
 - Run `stack sdist`. Upload every zip file to [hackage](http://hackage.haskell.org/)
 - Refresh the demo
 - Create a new release on github
 - Release new editor version(s).

## Testing the latest masters

 - For Haskell-tools it is easy. Just clone the repository and install it as described in the [install instructions](https://github.com/haskell-tools/haskell-tools/blob/master/documentation/installation.md#installation-last-build).
 -  For the Atom integration use the command `apm develop haskell-tools`. This will clone and install the atom integration for developer mode. You can use `atom -d` to run atom in development mode. This way it will not interfere with your normal atom environment.
