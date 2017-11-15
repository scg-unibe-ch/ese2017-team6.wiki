Your name is Shannon Guzman and you work as a logistician at odm.
Your are going to log in into the application and perform some logistic related tasks.
The data you provided us in the Excel sheet is already in the database.

# 1) Login into the application. 

- user name is "shannong"
- password is "password"

# 2) Create a new user
Last week you hired a new driver which needs to have a login for the application. He does not have a user account yet.  
  
Please create a new user with the following parameters:

- Username: martinm
- Firstname: Martin
- Surname: Muller
- password: password
- e-mail: muller@example.com
- Phone: 031 843 72 29
- Role: driver

# 3) Create a new truck
Since you have a new employee you have also purchased a new truck.  

Please create a new truck in the database with the following parameters:
- Truck name: Mercedes S
- Max cargo space: 300
- Max load capacity: 40000
- vehicle condition: active

# 4) Create a new article
You enterprise now sells a product, which you haven't sold in the past.
The new product is a book about software engineering. The book allways fits into a truck since it is very small compared to the other products your store is selling. You can just place it into the truck without needing a palette.
Please create a new article in the database with the following parameters:  

- Name: Software Engineering Book
- palettes needed: 0
- Weight: 1

# 5) Create a new order
You get a call from the customer Nightweel from Russia (already in the database, since it was on the Excel sheet).
Nightweel heared about the new book you are selling and orders 5 Books. Moreover it orders the article XKG-S-596 (already in the database, since it was on the Excel sheet).  

Please create a new order with the following parameters:
- Delivery date: 2017-11-25
- Customer: Nightwell
- **Products**:
- 5 x Software Engineering Book
- 1 x XKG-S-596

# 6) Plan the delivery order
You want your new driver _Martin_ (created in step 1) to deliver the order of the customer _Nightweel_ (created in Step 5) using the _Mercedes Truck_ (created in step 3).
## 6a)
Please create a new Route with the following parameters:  

- Date: 2017-11-25
- Driver: Martin Muller
- Truck: Mercedes S
## 6b)
Please assign the order you created in step 5 to the route you created in step 6a)

# 7) Show the route on map
Show the route you crated in step 6) on the map.

