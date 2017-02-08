## Using GHCi

  - use `stack ghci`

## Test the code

  - The test folder contains the test package. The test suite contains both unit and nightly tests.
  - Run it with `stack test`.
  - Continous integration is backed by Travis-CI. Status: [![Travis](https://img.shields.io/travis/haskell-tools/haskell-tools/master.svg)](https://travis-ci.org/haskell-tools/haskell-tools)
  - Test coverage is automatically calculated, but is currently very low because of generated fields/instances/references defined for API consistency but not being used by any refactoring: [![Coverage Status](https://coveralls.io/repos/github/haskell-tools/haskell-tools/badge.svg)](https://coveralls.io/github/haskell-tools/haskell-tools)

## How to contribute / develop your own refactorings?

 - If you want to create new refactorings, check out the [tutorial](https://github.com/haskell-tools/haskell-tools/wiki/How-to-write-refactorings%3F). Good general purpose refactorings should be shared with other developers by creating pull requests.
 - If you want to help with the development of the framework, check out the [Developer Resources](https://github.com/haskell-tools/haskell-tools/wiki/Developer-Resources).

## Repository contents

This repository contains 5 packages that provide different functionality, so you can choose which ones you need.
  - [![Hackage](https://img.shields.io/hackage/v/haskell-tools-ast.svg)](http://hackage.haskell.org/package/haskell-tools-ast) **haskell-tools-ast** contains the representations of our syntax tree and utility functions.
  - [![Hackage](https://img.shields.io/hackage/v/haskell-tools-backend-ghc.svg)](http://hackage.haskell.org/package/haskell-tools-backend-ghc) **haskell-tools-backend-ghc** contains how can our AST be generated from the different representations of GHC.
  - [![Hackage](https://img.shields.io/hackage/v/haskell-tools-rewrite.svg)](http://hackage.haskell.org/package/haskell-tools-rewrite) **haskell-tools-rewrite** contains functions for changing parts of the syntax tree.
  - [![Hackage](https://img.shields.io/hackage/v/haskell-tools-prettyprint.svg)](http://hackage.haskell.org/package/haskell-tools-prettyprint) **haskell-tools-prettyprint** enables us to pretty print the AST in its original form.
  - [![Hackage](https://img.shields.io/hackage/v/haskell-tools-refactor.svg)](http://hackage.haskell.org/package/haskell-tools-refactor) **haskell-tools-refactor** defines the actual refactorings.
  - [![Hackage](https://img.shields.io/hackage/v/haskell-tools-daemon.svg)](http://hackage.haskell.org/package/haskell-tools-daemon) **haskell-tools-daemon** is a backend for editor integration.
  - [![Hackage](https://img.shields.io/hackage/v/haskell-tools-cli.svg)](http://hackage.haskell.org/package/haskell-tools-cli) **haskell-tools-cli** is a command-line application for refactoring.
  - [![Hackage](https://img.shields.io/hackage/v/haskell-tools-demo.svg)](http://hackage.haskell.org/package/haskell-tools-demo) **haskell-tools-demo** is web application that demonstrate refactorings.