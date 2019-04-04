# Food delivery application for corportate employees.

Type of application: Web application.

Languages to be used:
    Front end - html, css
    Back end - node js
Data base to be used: Mongo DB

Project plan:
The project is divided amongst 4 girls based on the features.

1. **Login/ Sign up for the all users, owner: Pranitha**
    Tasks:
    1. Front end code. Completion date- 02/11
    2. Creating databases and insert data for users for employee companies (30 supported locations)  - 02/16 
    3. Insert data for the available chefs - 02/17
    4. Insert data for the delivery guys (only 3 but can be more in future) 02/18
    5. REST API for user validation  - 02/23
    6. Front end-back end integration & Redirection to various pages based on the user type - 03/09
    7. (pending)Should not allow to login if the user type is employee after 11 am. show an error message - 03/12
    8. (pending) User authentication/password checks - 03/16

2. **Screen for the delivery man, owner - Mounika**
   Tasks:
   1. Front end code for the screen to be displayed till all the orders are ready to ship - 02/11
   2. Front end code  for the screen to be displayed after all the orders are ready to ship - 02/13
   3. Allocate random orders to each delivery man and ability to update status(REST API and DB integration for statuses) - 02/24 
   (should be inline with Sindhura's task 3)
   4. Generate Graph with 30 locations and distances - 03/08(pending)
   5. Algo to decide orders for all the delivery men - 03/10(pending)
   6. Scheduling orders for each delivery man - 03/15(pending)
   7. Displaying order of deliveries for each delivery man - 03/06
   8. Ability to update status after each delivery - 03/06

3. **Screen for the Corporate employee, owner - Sindhura**
   Tasks:
   1. Front end code for the menu screen - 02/11
   2. Nav bar creation, cart creation - 02/15
   3. Placing the order, DB insertion with order details - 02/19
   3. Order tracking - 02/24
   4. Calculate cost of order - 03/26(pending)
   5. Disable place order button after 11 am - 02/28
   6. Back end- front end integ - 03/07

4. **Screen for Chefs, owner - Vijaya**
   Tasks
   1. Front end code for the screen to be displayed till all the orders are placed (till 11 am) - 02/11 
   2. Front end code for the screen to be displayed once all the order are placed (should be visible at 11 am) - 02/13
   3. Ability to mark the status as preparing for an order, mark status as ready to ship once the order is ready (REST API and DB integration for statuses) - 02/20 (should be in line with Sindhura's task 3) (Done)
   4. Front end, back end integration - 02/24 (Done)
   5. Keep computing overall order status for all the placed orders and notify delivery man screen once all the orders are ready to ship (logic needs to be decided 1st) - 02/28 (Done)
   6. screen to display once all the orders are ready to ship (can be the 1st screen too, to be decided later) - 03/03 (Still working)