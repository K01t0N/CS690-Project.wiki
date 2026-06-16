## Domain Model
<img width="536" height="315" alt="domain_model" src="https://github.com/user-attachments/assets/59b3c330-cb05-44df-9151-4509998c6fcf" />

## Activity Diagrams

### UC1: Place an order
<img width="902" height="731" alt="diagram_1" src="https://github.com/user-attachments/assets/7040c2ab-8528-4dd4-aa6f-de24cd7074b4" />

### UC2: Assign individuals to certain tasks for orders
<img width="944" height="629" alt="diagram_2" src="https://github.com/user-attachments/assets/670ab57b-8e47-4481-a73f-2e24407e150d" />

### UC3: Read orders
<img width="702" height="576" alt="diagram_3" src="https://github.com/user-attachments/assets/b9d069fa-90fb-4aa4-b0b6-9057295cc512" />

### UC4: Approval of order requests
<img width="796" height="567" alt="diagram_4" src="https://github.com/user-attachments/assets/7ee54da8-4b50-42d2-b9ab-1ca6e4347893" />

### UC5: Update customers on the status of their orders
<img width="945" height="553" alt="diagram_5" src="https://github.com/user-attachments/assets/889f6ae2-9df9-41c4-8040-67ff5bca54f1" />

### UC6: Create and delete employees
<img width="619" height="502" alt="diagram_6" src="https://github.com/user-attachments/assets/e6a6acd0-7270-49ed-a78a-ad57cee24915" />

## UI Design
Select mode: Customer OR Employee OR Manager

Customer
* Select task: Create Order OR View Order
* Create Order
    * Select repair type
    * Enter device
    * Enter name
    * Show order number and information
    * End
* View Order
    * Enter order number
    * Show information and status of order
    * End

Employee
* Select employee name
* View Order Queue
    * View Item Checklist
    * Start an item on the checklist
    * Complete additional requirements if the order has them
    * Finish an item on the checklist
    * Return to Order Queue
    * End

Manager
* Select task: View Order Queue OR View Requests OR View Employees
* Select Manager task: View Requests OR View Order Queue OR View Employees
* View Requests
    * Approve or reject order requests
    * If order request is approved, move order to Order Queue
    * Return to Requests
    * End
* Order Queue
    * Select Order task: Approve Item OR Complete Order OR Return Order
    * Approve Item
        * Approve completed item on checklist
        * Order is updated
    * Complete Order
        * Approve order for completion
        * Order is updated
    * Return Order
        * Confirm order as being delivered
        * Order is deleted
    * Return to Order Queue
    * End
* View Employees
    * Create an employee
        * Enter the name of the new employee
    * Delete an employee
        * Select employee name to delete
    * Return to Employees
    * End

## Architecture Diagram
Made in Excalidraw

<img width="1144" height="200" alt="architecture" src="https://github.com/user-attachments/assets/e095bc22-9130-4ee2-9313-f433ba6cea37" />
