# 1. Introduction

## Purpose
We want to have a software system that helps logisticians building tours. Tours consist of items that should be delivered to addresses. The truckers will see their tours on their mobile phones and will mark each item as delivered or not delivered. The system will also keep track of the time each tour has taken.
   
## Stakeholders
### Logisticians 
**What do they need to do?**   
They prepare the tours for the truckers. They decide which truck is going to deliver which item. They give the Truckers a list with the items the truckers should deliver and with the address of the customers.
  
**What do they except from the system?**   
* They need to have an overview of the pending orders.
* They should be able to group items to tours with a few clicks.
* They need to prepare tours with a few clicks and give a time estimation.
* They need to see rejected deliveries and be able to reschedule them.

### Drivers
**What do they need to do?**
They deliver articles/items to a customer by driving a truck on a tour. 

**What do they except from the system?**
* They should see their scheduled tours for the next few days on a mobile device.
* They should be able to mark deliveries as successful or unsuccessful on place.
* They should measure the amount of time it took them to finish a tour.
* They should be able to start and end a tour.
* They should see their route on a map.

### Customers
They receive the deliveries. 

### Management
Finances the software. Want to manage the same workload with less logisticians.

## Definitions
* OrderItem: An physical object which should be delivered to a customer. Consists of an Item, a Order and a tour. Has one of the following status: open, shedueld, delivered.
* Item: Object that can be theoretically delivered to a customer. Item has a space that it uses in the truck.
* Order: Contains items a customer and an adress.
* Tour: Contains one or more deliveries, starts and ends at the company. A tour starts when the truck leaves the company and finishes when the truck has finished every delivery, returns to the company and measured its time.
* Truck: Is driven by a driver and makes tour. Contains several OrderItems. A truck has a capacity.

## System Overview
The System will be a client-server application, the most common browsers as chrome and firefox will act as clients. The application follows a MVC architekture. At least one part of the application will be a responsive webpage to be usable on a mobile device.

# Overall description

## Use cases
   
![UseCase](https://github.com/scg-unibe-ch/ese2017-team6/blob/master/delivyZustaende.jpg)
## Actor characteristics
  
### Logistician
Works on a desktop computer, he has an overview of the pending orders, schedules deliveries and assembles routes. He sees the route statistics.
### Driver
The driver accesses the application mostly via a mobile device. He executes a route and sees every delivery and its items. He finishes each delivery on the route by clicking "delivered" or not "delivered/declined" 

# Specific requirements

## Functional requirements
### Items:
* The logisticians creates Orders(Task: Create new Order) which consist of a Client and a delivery address and several OrderItems. After an item is created it belongs to the items that should be delivered (has status “open”. OrderItems can only be deleted if they were not delivered yet (if they have status “not delivered”).
* OrderItems have the status „delivered“, „scheduled“, „open“. After creation the have the status „open“. Once they are assigned to a route they get the status „scheduled“. Depending on whether the trucker is able to deliver the change to „delivered“ or again to „open“.
   
### Trucker:
* A Trucker is created by the logistician  (Task: Manage truckers) and only consists of a name. Truckers can be deleted, so that they do not longer show up in the route creation.
* In a first step a Trucker is assigned to a truck and allways drives the same truck. 
   
### Creation and administration of Routes:
* A route is created by the logistician (Task: Create new route). The logistician first selects a Trucker from the trucker list and afterwards selects one or more OrderItems with the status „open“. During the creation of a route he gives also an amount of time that he expects the route to take. The items which are assigned to a route get the status „schedueled“.
* Routes have three status: „not startet“, „ongoing“, „done“. Only routes with the status „not started“ can be deleted or manipulated. If a route is deleted all OrderItems in that route will change the status from „scheduled“ to „not delivered“.
* The logistician can access a list with all routes (Task: Show routes) where he sees the Trucker, the expected time and the effective time the route took. By clicking on a route he can see the items which are in the route. Only routes with the status „not startet“ can be deleted or manipulated.
   
### Execution of routes:
* A driver can select to view the route on the map(Task: Show route on map) with the status „not startet“ and can there start the route. The starting time of the route is registered and the route gets the status „ongoing“.
* The driver sees on the ongoing routethe next delivery that he has to execute. He can press „accept delivery“ or „reject delivery“ for each delivery. Depending on his choice the status of the items change from „on route“ to "finished" or to „not delivered“. In the „not delivered“ case the item shows up again when a logistician is going to create a new route.
* The Route changes itßs status to done, when the driver finished the route (even if he rejected deliveries).
   
![AddDriver](https://github.com/scg-unibe-ch/ese2017-team6/blob/master/UIAddDriver.jpg)
![UIManageDrivers](https://github.com/scg-unibe-ch/ese2017-team6/blob/master/UImanageTruckers.jpg)
![UIDriver](https://github.com/scg-unibe-ch/ese2017-team6/blob/master/UIdriver.jpg)
  
## Nonfunctional requirements
Platform: The application should run on a server an be accessible from the internet. Some stakeholders might access the application from a mobile device. A responsive design might be needed.
Database and language: MySQL and JAVA
Security Concerns: Every user should have a secure login, the data should only be accessible when logged in. 

# Open Questions:
* Should it be possible to split an order into multiple deliveries? Is possible from our implementation since a tour consists of OrderItems and the OrderItems can come from different orders.
* Should it be possible to group multiple orders into one delivery? Is possible from our implementation since a tour consists of OrderItems and the OrderItems can come from different orders.
* We do not need an inventory in the first place.
* How do you find out when a truck is full? Each truck has a capacity. They have small and large trucks. Each item has the same size in a first step.
* How do you load the truck, are the items stacked or free accessible? free accessible, we do not have to take this into account. 
* Do you need to know the order history of a customer? Do you need a customer relationship plugin? Maybe the customer could get an e-mail or SMS when a OrderItem is going to be delivered.
* Should the driver see the delivery address on his user interface? 
* How do you create your orders? How does a order look like? Who creates them? They consist of large machines. They come in in different ways like Fax, e-mail, Phone. We can assume the logistician translates them into the System.
* How should the software be able to propose tours: Is it enough if we store the adresses in the first place?
* Who is person who monitors the tours?
* Does the driver need a offline capability? Not needed. Homepage is enough.
