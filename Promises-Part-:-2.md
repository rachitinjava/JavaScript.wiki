how to create a Promise?

const pr = new Promise(function(resolve,reject) {

//some condition
const error = new Error("Cart is not valid");
reject(error);

//logic for resolve
resolve(someid);

}

How to handle promise error?
By using catch