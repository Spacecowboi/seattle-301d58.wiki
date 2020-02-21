## Call stacks
- A *call stack* is a mechanism for an interpreter to keep track of its place in a script that calls multiple functions - what function is currently being run, and what functions are called from within that function.
- The call stack is primarily used for function invocation. Since the call stack is single, function execution is done one at a time from top to bottom. Which means that the call stick is synchronous.
- Understanding the call stack is vital to Asynchronous programming.
## Biggest take-aways
 - The call stack is single-threaded. Meaning it can only do one thing at a time.
 - Code execution is synchronous.
 - A function invocation creates a stack frame that occupies a temporary memory.
 - Last in, First out data structure.