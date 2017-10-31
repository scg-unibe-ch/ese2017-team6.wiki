# Test Case: Should add order to customer
_Go to /createForm, add a customer and add a order to the customer. In /showJob the newly created order should be shown with the valid customer._
* Fails, the customerId in /showJob is always 0. 
* Reason: the customer is not passed to /orderForm and no relationship between customer and orderItem

# Test Case: We can add an order without assigning a customer
_Go to /orderForm. No question about the customer is made and you can pass an order without assigning a customer._
* Same reason as with issue 1 above. 

# Test Case: Call /jobs and expect a list of jobs
_Get /jobs and expect a list of jobs._
* Fails, `java.lang.NullPointerException: null
	at hello.MainController.listProductOrders(MainController.java:34) ~[classes/:na]`
* Reason: `List <> listAllJobs()`  doesn't work with CrudRepository, try using JpaRepository 'findAll()'

# Test Case: Set the amount of a Position equal to a date.
_Go to the form for creating a new order (/orderForm) and introduce a date (10/02/2017) in the Menge field. This is accepted and stored into the database._
* Fails: Should only accept positive integers 
* Reason: You should not save the amount as String but as int in the class ProductOrder. 
* Apparently, the bug only appears when using Internet Explorer, but anyways you should not be able to store an arbitrary String as amount in the database.