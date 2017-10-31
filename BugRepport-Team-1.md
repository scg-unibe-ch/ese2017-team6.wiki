# Test Case: Should add order to customer
_Go to /createForm, add a customer and add a order to the customer. In /showJob the newly created order should be shown with the valid customer._
* Fails, the customerId in /showJob is always 0. 
* Reason: the customer is not passed to /orderForm and no relationship between customer and orderItem