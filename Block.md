area between {
let a = 10;
const b = 20;
var c = 30;
 }

a and b are in blocked scope
c is in global scope

if 
var a = 10;
{
var a = 100;
console.log(a); //100
}
console.log(a); //100
the reason is though internal a shadowed the external a but a resides in the global scope.


if
let b = 20;
{
let b = 200;
console.log(b); //200 --  blocked scope
}
console.log(b); //20 -- script scope

Illegal Shadowing:
let a = 10;
{
var a = 100; //not permitted
}


each block has its own lexical scope

Rules that is applicable to function is also applicable to arrow function.