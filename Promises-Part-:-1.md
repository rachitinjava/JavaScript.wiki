const cart=["mobile","charger"];

createOrder(cart, function(orderId){
   proceedToPayment(orderId);
});

**with promises**:

const promise = createOrder(card);

promise.then(function(orderId) {
proceedToPayment(orderId)
});

What a promise object consists of ?
1) Promise State - Pending, fulfilled, rejected
2) Promise Result - undefined, value

It is a container for a future value. Promise is an object that represents **eventual completion or failure of async operation**.

Promise objects are immutable. No boby can change its data and mutate it and we can pass where ever we can.

How to resolve the call back hell using promise?

createOrder(cart)
.then(function (orderId) {
  return proceedToPayment(orderId); //**ensure to have return statement for the next return to work**
}
.then(function (paymentInfo) {
  return updateWalletBalance(paymentInfo);
}

