Even for an empty js file. Javascipt engine will create a window object into the global space. we can access this from anywhere.

whenever, any java script program is run a global object (in case of browser it is window), a global execution context is created along with this variable is created.

this this is created even for the functional execution object. this is created for the global execution context. this for global execution context is equals to window (this === window is true for global).

global execution context is the window.

var a=10;

console.log(a);
console.log(this.a);
console.log(window.a);

these all are same.




