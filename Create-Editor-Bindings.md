**TODO: how to check which files are up-to-date and which can be refactored**


It is likely that Haskell Tools in not available in your favourite editor. You can solve the problem in two ways. You either use the command line interface to refactor your code. It can be inconvenient, but doesn't require you to use another editor. On the other hand, if your editor supports plugins, or you can change the source code, you can create a binding for Haskell Tools.

If you decided to create a binding for Haskell Tools Refact, you can use the ht-daemon server. When you run the executable, it will listen on the given port (4123 by default) and respond to client messages as it is described in [the protocol description](https://github.com/haskell-tools/haskell-tools/blob/master/documentation/haskell-tools-refactoring-protocol.md).

While writing this guide I assume the following things about your editor. If one or more statement is not true, than check the end of this guide for solutions. 
 - It has the concept of projects and source folders inside the project.
 - It supports multi-threading and socket communication.
 - Can put markers in the source code (for signalling the location of errors or warnings).

## User Input

Create a submenu wherever you like. It should have:
 - A Start/Stop Haskell Tools Refact menu item
 - One menu item for each refactoring you want to use from Haskell Tools Refact

Associate keybindings with the new commands as you like.

Hook up listeners for the following actions:
 - A folder is added to the current project
 - A folder is removed from the current project

## State

The editor integration should have two main component, the server manager and the client manager. Both should be singleton objects.

Server manager:
 - Starts the Haskell Tools server instance.
 - Stops the server when needed.

Client manager
 - Maintains a socket connection with the server.
 - Sends messages to the server on object requests. 
 - Checks if the server is still alive, otherwise restarts if.

### Client manager

The client manager should run two extra threads. One thread is used to receive server responses. It should do an infinite loop with a socket receive operation (`recv` in most languages), and perform the correct action for the incoming messages (see below).

## Reactions from the server

 - `KeepAliveResponse`: This is the standard response for `KeepAlive`. Shoud decrement the keep-alive counter.
 - `ErrorMessage`: This response is returned when the given refactoring cannot be performed out of a user or system error, it might mark the use of an unallowed language element.
 - `CompilationProblem`: This message is sent when the server cannot compile the submitted sources. Should display a marker at the source range given in the message, with the given problem text.
