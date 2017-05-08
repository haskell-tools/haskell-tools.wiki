The following tests and operations must be done before each 

 - Bump the version.
 - Run the unit tests with `stack test`
 - Check that the CI servers also correctly run the tests
 - Check that the project can be built with latest stackage snapshot.
 - Run the stack test (approx. 1 day to run): `stack exec ht-test-stackage -- -no-retest <last-snapshot>`
   - first you should make sure that you have a stackage-test folder with a `stack.yaml` file:
     ```yaml
     resolver: lts-8.6
     packages: [ tested-package ]
     ```
   - `last-snapshot` should be a text file containing the names and versions of the packages in the latest stackage snapshot.
   - the results will be written out into the `results.txt` file
   - After the tests finished you should diff the result with the previous one to see if something is gone wrong
   - Format the results as a list of `package-version;result[;issue-num]`
 - Run `stack sdist`, check if there is no error
 - Delete the source code folders, extract the produced zips and check if everything compiles and no test files are missing. Run the tests.
 - Update CHANGELOG.MD
 - Upload every zip file to [hackage](http://hackage.haskell.org/)
 - Refresh the demo
 - Create a new release on github