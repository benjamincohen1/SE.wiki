## Product Requirements
***
**Team:**	<your teams account and name in black>

## Brief problem statement 

The objective of this project is to create a new vending machine system that will allow for easier operation, management, and data analysis of the machines, products, etc. Three applications will be constructed to allow for better use from the standpoints of the customer, restocking employees, as well as the management and/or owners. The customer-side application will allow for easier access to purchasable goods from the vending machine itself, and provide a clear and accessible method of product sales. The restocking-side application will relieve some unnecessary work from restocking employees, by keeping track of inventory (how much of a product remains, expired/recalled products, etc.), and remove some of the extraneous busywork associated with restocking. The management-side application will allow for owners and managers to view sales data and analytics from each of the operational machines, and allow them to rearrange and determine what should be sold in each machine, and relay any changes to the restocking employee. 

##Stakeholders 
* Customers.
* Company owners specializing in vending goods.
* Product distributors (Frito-Lay, Herr's, etc.)

## Users profile
* Customers will be using the system, from within the Customer Application. 
  * All customers should be assumed to have little to no knowledge of any computer system (Toddler level)
  * Customer should only be aware of basic vending machine operation (Press button, enter payment, recieve food)
* Restocking employees will be using the system, from within the Restocking Application.
  * Employees using the system should be assumed to have fair knowledge of everyday electronics (mobile devices, home computers, basic applications. Teenager level.)
  * Employee must be able to navigate any menus within the application, but not be forced to understand any extreme/unclear design choices.
* Managers/Owners will be using the system through the Management Application.
  * Users should have more specialized knowledge of the system, and be able to navigate through the management interface with a higher degree of understanding.

## System requirements

Three applications, written in Java, must be constructed in order to provide services to the customers, managers, and restocking employees of the vending machine company. A terminal-based version must be constructed by Release 1. In addition, using JFrame, a GUI must be constructed by Release 2. 

## Feature requirements (user stories)



| No. | User Story Name | Description | Release |
| --- | --------------- | ----------- | ------- |
| 1   | _CustomerPayment_ | As a customer, I want to make purchase several items, with one single transaction. | R1 |
| 2   | _CustomerGUI_   | As a customer, I want to be able to use an easy-to-navigate GUI. | R2 |
| 3   | _RestockerMarketing_ | As a restocker, I wish to only have to restock as the app tells me, no marketing decisions made by me on the spot. | R2 |
| 4   | _RestockerExpired_ | As a restocker, I wish to know exactly what in the machine has expired or been recalled, in order to clearly indicate what must be removed. | R1 |
| 5   | _RestockerInventory_ | As a restocker, I wish to know exactly how much of a product is left in the machine, and now much must be restocked, due to recalls, expiration, or simply being purchased. | R1 |     
| 6   | _ManagerData_        | As a manager, I want to be able to view real-time analytics from each machine, that shows the sales information from that location. | R1 |    
| 7   | _ManagerItemPlacement_ | As a manager, I want to be able to move items in the machine, to sell more of an item that might not be selling as well. | R1 | 		
| 8   | _ManagerMothership_ | As a manager, I want to be able to do this all through a remote PC terminal at the office. | R1 |
| 9   | _ManagerReport_     | As a manager, I want to view full sales reports of any and all sales at any machine. | R1 |
| 10  | _ManagerAutomove_   |  As a manager, in addition to manual placement, I wish to be able to have placements changed for me, depending on current item sales. | R2 |	
							

## Use case diagram

_Read the instructions below and fill in the table. Delete all the blue text before adding this to your repository or turning it in to your instructor._
_Draw the UML use case context diagram for the system. Make sure the use cases shown in the diagram correspond to the user stories described in the previous section._

![UML](http://i.imgur.com/Fk0NC6T.png)


## Use case description
* **Use Case Number:** UC-01
* **Use Case Name:** CustomerPayment
* **Overview:** The customer wishes to be able to purchase multiple items in one, single checkout action.
* **Actors:** Customer.
* **Pre-Conditions:**  * Machine must be stocked with at least one purchasable, non-perished/non-recalled item.
* **Scenario Flow:** Main Flow: 
1. Customer approaches machine.
2. Customer selects one or more items he/she wishes to purchase.
3. Upon selecting all items, customer presses "Check Out" button.
4. Machine displays how much money is due.
5. Customer pays (assuming exact payment)
6. Machine dispenses goods.
7. Machine resets, ready for next customer.
* Alternate Flows: 
  * Customer wishes to cancel entire purchase.
  * Customer wishes to cancel only parts of purchase.
  * Selected item is not available for purchase (Out of stock, expired, recalled)
* **Post-Condition:**
  * All goods dispensed.
  * Machine records sales on internal sales tracker.
  * Machine returns to main purchasing GUI for next customer

***

* **Use Case Number:** UC-02
* **Use Case Name:** RestockerInventory
* **Overview:** The restocking employee wishes to know exactly what must be removed and placed within the machine, and where in the machine to place it. Employee should not be forced to make any marketing decisions on the spot.
* **Actors:** Restocking Employee.
* **Pre-Conditions:**  * Machine should not be fully restocked. Machine should have at least one item missing, recalled, or expired, although it would be more appropriate to have multiple instances of missing items.
* **Scenario Flow:** Main Flow: 
1. Employee checks application, learns what must be removed from machine, and in what quantity.
2. Employee checks application, learns what must be added to the machine, and in what quantity.
3. Employee obtains new product from truck.
4. Employee opens machine, setting machine into RESTOCK mode.
5. Employee removes and replaces product, as outlined by application.
6. Employee closes machine.
7. Employee resets machine to CUSTOMER mode.
* Alternate Flows: 
* **Post-Condition:**
  * All goods in machine are fully stocked, non-expired, etc.
  * No expired or recalled goods are left remaining in the machine.
  * Machine returns to main purchasing GUI for next customer

***