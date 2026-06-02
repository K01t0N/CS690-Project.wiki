Welcome to the CS690-Project wiki!

## Scenario

#### A Day in the Life of Theo
#### Morning
Theo opens a small computer repair shop. A customer brings in a laptop that will not turn on, but Theo is not sure how many repair jobs are already waiting. “I need to know our repair queue before promising a completion date,” he thinks.

#### Late Morning
A technician asks whether a desktop repair needs a new power supply or just diagnostics. Theo checks a handwritten note and cannot tell what the customer approved. “Repair jobs need clear service approval,” he says.

#### Lunch
A customer calls asking if their tablet is ready. Theo checks with two technicians before finding out it is waiting for a replacement screen. “Customers should get clear status updates without us searching around,” he thinks.

#### Afternoon
A technician finds personal files on a customer’s computer while preparing a data backup. Theo reminds the team that customer data must be handled carefully. “Data privacy instructions need to be recorded with the repair,” he says.

#### Evening
Before closing, Theo reviews the day. One completion date was promised without checking the queue, one repair approval was unclear, one device was waiting for a part, and one job needed privacy handling. “We need a simple way to manage devices, repair jobs, parts, approvals, and customer updates,” he thinks.

## Requirements:

**Business Requirement:** Increase the efficiency of operations, number of completed repairs, and overall customer satisfaction.

**Use Cases, Functional Requirements, and Nonfunctional Requirements:**

- UC1: Place an order
    - [FR1: For customers, the system will display a list of the types of repairs to choose from](https://github.com/K01t0N/CS690-Project/issues/3)
        - **High priority:** Customers need to be able to place orders in a way that the system can understand and relay to the employees.
    - [FR2: The customer’s order will be sent for a manager to approve.](https://github.com/K01t0N/CS690-Project/issues/4)
        - **High priority:** The employees need to notify the customer when their order is completed.
    - [NFR1: The menu will be simple to interact with for customers.](https://github.com/K01t0N/CS690-Project/issues/5)
         - **Low priority:** This will improve the overall customer experience, but will be added after creating the program for the customers

- UC2: Assign individuals to certain tasks for orders
    - [FR3: Each item on the checklist will require one or more employees to work on it.](https://github.com/K01t0N/CS690-Project/issues/6)
        - Low Priority: This can ensure that items in an order are being completed.
    - [FR4: Items will be approved by a manager once they are completed](https://github.com/K01t0N/CS690-Project/issues/7)
        - Medium Priority: This makes sure that orders are being completed properly.

- UC3: Read orders
    - [FR5: The queue will display a list of orders including order type, instructions, customer name, special considerations, and current status](https://github.com/K01t0N/CS690-Project/issues/8)
        - High priority: Employees need to read the orders from the queue in order to figure out what to work on.
    - [FR6: The queue will include a viewable checklist for each order and who completed each item on the checklist](https://github.com/K01t0N/CS690-Project/issues/9)
        - Medium priority: While important, the queue of orders itself needs to be added first.
    - [NFR2: The queue will be easy to read for employees.](https://github.com/K01t0N/CS690-Project/issues/10)
        - Low priority: Once the queue is built, the interface can be made more user-friendly for employees to read.
- UC4: Organize orders/repairs based on completion date or special instructions
    - [FR7: The queue will provide sorting and grouping options based on completion date or additional requirements](https://github.com/K01t0N/CS690-Project/issues/11)
        - Low priority: By default, orders will appear by when they were first ordered (like a queue). This will provide additional display options for employees.
    - [FR8: The queue will add additional instructions to orders that require privacy handling](https://github.com/K01t0N/CS690-Project/issues/12)
        - Medium priority: This will ensure that orders waiting on an item or require further steps get what they need
- UC5: Update customers on the status of their orders
    - [FR9: A manager will confirm that the order is finished and ready](https://github.com/K01t0N/CS690-Project/issues/13)
        - High priority: Customers need to know when an order is done
    - [FR10: The status of an order will be updated by a manager when each task is completed.](https://github.com/K01t0N/CS690-Project/issues/14)
        - High priority: Customers need an easy way to see if their order is finished
    - [FR11: After the customer gets their device, a manager will remove the customer’s order from the queue](https://github.com/K01t0N/CS690-Project/issues/15)
        - High priority: The queue needs to be clean and organized so orders can be processed more efficiently.
- UC6: Create and delete employees to/from managers
    - [FR12: A manager will create a new employee](https://github.com/K01t0N/CS690-Project/issues/16)
        - Medium Priority: While creating employees can be done manually, this helps simplify the process, reducing potential bugs.
    - [FR13: A manager will delete an employee](https://github.com/K01t0N/CS690-Project/issues/17)
        - Medium Priority: Even though employees can be manually removed, this creates a systematic approach, and decreases the risk of errors.

## Constraints
1. The UI will be console-based.
2. I have to use the latest version of dotnet (currently 10).

## Prototype

<img width="508" height="364" alt="Prototype_0" src="https://github.com/user-attachments/assets/9a70e042-0c6b-42e2-bbdb-84d22b9ee77f" />
<img width="584" height="367" alt="Prototype_1" src="https://github.com/user-attachments/assets/45a68add-8334-46fb-9e6b-d86c4e1fea1a" />
