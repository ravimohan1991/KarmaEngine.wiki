An entry point in a program is basically piece of code which which is executed when OS passes the control to the program. Generally, the entry point has access to commandline arguments.

In Karma engine, the entry point is dealt with in the engine itself. This is done in order to provide a systematic handling of memory (allocating memory on heap and freeing it etc) and avoid abuse. The entry point can be seen [here](https://github.com/ravimohan1991/KarmaEngine/commit/faf91175ebed5c66e17307ac71c80f6fa78461b8#diff-e6651b6455845253e3f0b73c5a5306e22800c9da6ac8d4236523cdcad339c764). 

The client is responsible to implement the function ``` Karma::CreateApplication() ```