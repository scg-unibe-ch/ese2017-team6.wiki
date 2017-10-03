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

### Customers
They receive the deliveries. 

### Management
Finances the software. Want to manage the same workload with less logisticians.

## Definitions
* Items: An physical object with should be delivered to a customer.
* Order: Results in a delivery. Contains items.
* Delivery: Created by a logisticans from an order. If mostly part of a tour and is shown as a tour-node, a driver finishes a delivery by reaching the address and marking the delivery. A finished delivery can be successful or unsuccessful. If unsuccessful a logistician should reassign the delivery to another tour.
* Tour: Connect multiple deliveries, starts and ends at the company. A tour starts when the truck leaves the company and finishes when the truck has finished every delivery, returns to the company and measured its time.
* Truck: Is driven by a driver and makes tour. Contains several deliveries.

## System Overview
The System will be a client-server application, the most common browsers as chrome and firefox will act as clients. The application follows a MVC architekture. At least one part of the application will be a responsive webpage to be usable on a mobile device.

# Overall description

## Use cases
![UseCase](https://github.com/scg-unibe-ch/ese2017-team6/blob/master/delivyZustaende.jpg)
## Actor characteristics

# Specific requirements

## Functional requirements

## Nonfunctional requirements

# Open Questions:
* Should it be possible to split an order into multiple deliveries?
* Should it be possible to group multiple orders into one delivery?
* How do you find out when a truck is full?
* How do you load the truck, are the items stacked or free accessible?
* Do you need to know the order history of a customer? Do you need a customer relationship plugin?
* Should the driver see the delivery address on his user interface?
* How do you create your orders? How does a order look like? 
* Who is person who monitors the tours?
* Does the driver need a offline capability? 
