All code in the java script is executed inside an execution context.
Execution Context consists of 
1. All variables and functions are stored in Memory section in the execution context. This memory component is also known as variable environment.

2. There is another component where the code is executed. This is known as thread of execution.

Javascript is a synchronous, single threaded language. This means one command at a time and in s specific order.

This execution context is created in two phases :
1) Memory creation phase: variables created with value as undefined. functions are created with the code as value.
2) Code execution phase : variables will be assigned values

Every function will be executed in separate thread of execution.

square(n) -> n is argument; where as at the implementation side it is the parameter.

once program is done, global execution context is deleted.

what's is a call stack?
at the bottom of the stack we have a global execution context.

Call stack maintains the order of execution of the execution contexts.



