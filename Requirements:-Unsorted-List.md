This is simply a list of requirements determined from QA sessions, and initial developer/consumer dialogue. Feel free to alter and update as you wish.

### General Requirements
* 3 primary apps to implement: restocker, customer, manager.
* Restocker app will allow for easier method of determining what should be added/removed/relocated in machine.
* Customer app will allow customer to easily order many items, with only one checkout.
* Manager app will allow the viewing of analytics and purchase histories of each machine.
* Whole system must support time simulation.
* Cannot be in more than one mode at a time (customer/restocker/manager)

### Restocker App
* Able to view any recalled/expired items in machine.
* Keeps running tally of how many purchasable items are left in machine, reports when item is out of stock.
* If item is recalled or expired, counts as item being purchased (requires restock).
* No marketing, simply provide orders to add/remove/rearrange items.

### Customer App
* Able to handle multiple purchases with one payment.
* Order -> View purchase list -> Payment -> Item Dispensed.
* Assume everything is done with exact change ( one big PAY NOW button)
* Do not allow customer to purchase expired/recalled items.
* GUI will have BIG BUTTONS. BIG. LIKE SUPER MONDO MEGA BIG.

### Manager App
* Able to view data and analytics for each machine.
* Able to move items in machine to better sell items with low sales.
* Done remotely through PC terminal at "Mothership"
* View sales reports for each individual machine.

### Stretch Goals
* Individual "card swipe" accounts, keep track of personal data.