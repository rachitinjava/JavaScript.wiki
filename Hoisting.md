Hoisting
--------

 During memory creation phase in the execution context, the function code actual copy is added to memory and variable is added with the undefined

 Even before the code start executing the memory is allocated to variable and function.

 For arrow function, the var func = () => {} will give it is not a function error if we try to invoke this before declaration. The reason is it will be treated as variable assignment and it will not be copied like usual function. This is same as if you assigned an anonymous function to a variable.



 