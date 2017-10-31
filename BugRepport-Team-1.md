# Test Case: Should add order to customer
_Go to /createForm, add a customer and add a order to the customer. In /showJob the newly created order should be shown with the valid customer._
* Fails, the customerId in /showJob is always 0. 
* Reason: the customer is not passed to /orderForm and no relationship between customer and orderItem

# Test Case: Call /jobs and expect a list of jobs
_Get /jobs and expect a list of jobs._
* Fails, `java.lang.NullPointerException: null
	at hello.MainController.listProductOrders(MainController.java:34) ~[classes/:na]`
* Reason: `List <> listAllJobs()`  doesn't work with CrudRepository, try using JpaRepository 'findAll()'