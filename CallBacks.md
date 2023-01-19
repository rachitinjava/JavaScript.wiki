Javascript is a synchronous, single threaded language and it can execute one thing at a time. It has one call stack and it can execute one thing at a time.

Callback function plays a very important role in writing asynchronous code in javascript. 

whenever, we need next function to be called after the current function finishes then we pass the next function as callback function. It is the responsibility of the current function to call the callback function.

**what is a callback hell?**
one call back inside another callback inside another callback.
it is not maintainable.

**Inversion of control**: This is happening when we pass the callback function to other function. The other function may or may not call my callback function. I am on the mercy of the other function to call my function.



