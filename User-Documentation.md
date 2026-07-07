## User Document

This manual contains the necessary information to use this software.

### Startup

In the terminal, type `dotnet run` to start the software.

## For Customers

### Create a New Order

When selecting a mode, select `customer`.

<img width="285" height="175" alt="select_mode_customer" src="https://github.com/user-attachments/assets/6145348e-b895-4026-b2d8-1078bfebebb2" />

When asked what to do, select `New Order`.

<img width="296" height="133" alt="cutomer_select_new_order" src="https://github.com/user-attachments/assets/a90005a5-3ca8-474b-8673-b0cb0cae7400" />

Of the available options, choose the one that best matches your device’s problem.

<img width="317" height="207" alt="repair_type" src="https://github.com/user-attachments/assets/1a975887-edc9-4556-83f9-f63df3b37e69" />

After this, enter the name of your device, as well as your name. You will then receive a number that uniquely identifies your order. Write it down so you can view the status of it later. The request will not be seen with the rest of the orders until a manager first approves the request.

<img width="372" height="165" alt="get_order_number" src="https://github.com/user-attachments/assets/2259160f-b97c-4ab0-9c0a-94f784db1026" />

### View the Status of an Order

When selecting a mode, select `customer`. When asked what to do, select `View Order`.

<img width="289" height="154" alt="customer_select_view_order" src="https://github.com/user-attachments/assets/ec920284-b9c4-4300-905d-ab1032585e85" />

Enter the number of the order that you received when you first placed the order. If the number is correct, you will receive the order type (problem), device, and name of the order. If the status of an order is `finished`, that means the device is ready to be picked up.

<img width="336" height="209" alt="view_order" src="https://github.com/user-attachments/assets/97a4958f-67ce-4f0f-86ce-5af3fc5eeb69" />

## For Employees

### Viewing Orders

When selecting a mode, select `employee`.

<img width="231" height="153" alt="select_mode_employee" src="https://github.com/user-attachments/assets/509886c5-3aae-487c-ba3c-b9ccc8defd63" />

If no employees are currently in the system, you will be prevented access into the employee mode. If there are employees in the system, select an employee name from the list.

<img width="310" height="171" alt="select_employee" src="https://github.com/user-attachments/assets/7649adb9-78e2-4a74-b0d7-ea14b426e268" />

If no orders are currently in the system, the program will indicate this and the program will only have an end choice. Requests created by customers will not appear as orders until they are approved by a manager. If there are orders in the system, you will be shown these orders in a list.

<img width="763" height="330" alt="order_queue" src="https://github.com/user-attachments/assets/2245621d-4de9-42eb-8061-d38929455de3" />

Orders appear on the console in a tabular format. The leftmost `column` is the order id, followed by the type (problem), then the device and name. Select which order you want to work on, or select `end` to end the program. After selecting an order, you will be shown different tasks to choose from based on the status of the order. The menu will always have a `back` option to view other orders or end the program.

### Start and Join Order

If the order status is `not started`, this means no one is assigned to the order, either because the order hasn’t been started yet or an employee left the order. Selecting `start order` changes the order status to `started`. It also adds the current employee name of the user to the list of employees for that order. If the order status is `started` and the current employee is not assigned to the order, only the option `Join Order` is added to the menu options. This simply adds the current user to the order and does not change the status of the order.

<img width="904" height="451" alt="employee_start_order" src="https://github.com/user-attachments/assets/eb2b2ad7-74f5-48b1-9d77-4f77f94e5fca" />

### Leave Order and Finish Order

If the order status is `started` and the current employee is assigned to the order, the options `Finish Order` and `Leave Order` will both be added to the menu options. `Finish Order` changes the order status to `waiting for approval`, and the order will wait for a manager to approve that the order is completed. `Leave Order` will remove the current employee from the order. If the only employee assigned to an order selects `Finish Order`, the status of the order will change back to `not started`.

### Completing Tasks

Each order contains a series of tasks. Employees can start, join, leave, or finish a task, just like an order. Once a task is finished, it is sent to a manager to review before the next task in the series is available. Select an option and confirm with “Yes”.

<img width="896" height="420" alt="employee_start_task" src="https://github.com/user-attachments/assets/d2efa846-21b8-41e2-90e2-536df4009adb" />

### Data Handling Instructions (Employees)

Depending on the type of order, there may be additional instructions involving proper handling of data. If an order has this, it will be indicated in the rightmost column of the order queue.

<img width="763" height="330" alt="order_queue_additional_instructions" src="https://github.com/user-attachments/assets/0fa4652b-153e-4066-b4b2-d6b931ea2af4" />

When viewing the order, the additional instructions will be listed.

<img width="1004" height="499" alt="additional_instructions" src="https://github.com/user-attachments/assets/c7250d56-e4ff-4358-9d5a-5da7ee177f94" />

### Orders Waiting for Approval

If the status of an order is `waiting approval`, no actions are allowed from an employee. Only a manager can either mark an order as complete or delete the order.

### Sorting Orders (Employees)

By default, orders are sorted by their completion date ascending. To change how the orders are sorted, select `Sort Options`. From here, different sorting options are available. This includes ID, date, and name, both ascending and descending.

<img width="385" height="210" alt="sort_by" src="https://github.com/user-attachments/assets/ff22bcd7-8eb9-4221-a067-a19074fca8fe" />

## For Managers

### Manage Requests

When selecting a mode, select `manager`.

<img width="196" height="148" alt="select_mode_manager" src="https://github.com/user-attachments/assets/005ab258-e62a-45e9-8a85-66f48b7ab82b" />

When asked what to do, select `Manage Requests`.

<img width="263" height="137" alt="select_manage_requests" src="https://github.com/user-attachments/assets/8e95af94-088a-4cef-ae00-a8c363e63297" />

When a customer creates a new order, the status of the order will be `request`, indicating it has not been approved yet. When selecting a mode, select `manager`. When asked to select a task, select `Manage Requests`. This will display requests similar to how orders are shown to employees.

<img width="514" height="291" alt="manage_requests" src="https://github.com/user-attachments/assets/9a845d22-a89a-4131-9f45-e0c024cfaf85" />

### Accept or Reject a Request

Requests can either be accepted or rejected. `Accept` changes the status of the order to `not started` and employees will be able to add themselves to the order. `Reject` deletes the request.

<img width="688" height="234" alt="approve_reject_request" src="https://github.com/user-attachments/assets/b3c110d6-71fd-4556-b6df-7bd939488c79" />

### Accepting a Request and Setting a Completion Date

When a request is created, the completion date is set to the default date value, according to Csharp’s default. After selecting to approve a request, a manager will be asked to either give the order a date suggested by the system, or enter a custom date for completion.

This is how the suggested date is calculated: `orders.json` contains a key `“defaultDays”`, which is set to `3.0` by default. If no orders are in the queue before approving the order, the suggested date will be the current local day plus the number of default days. If there are orders in the queue before approving a request, the suggested date will be the latest date from the list of orders, plus the number of default days. The value of `defaultDays` in `orders.json` can be changed to any value (in days). However, it must be a double data type (decimal or integer followed by a decimal and zero).

<img width="303" height="212" alt="date" src="https://github.com/user-attachments/assets/acd410e1-b3d7-40b5-b1f9-17ddf46b8999" />

### Manage Orders

When selecting a mode, select `manager`.

<img width="196" height="148" alt="select_mode_manager" src="https://github.com/user-attachments/assets/005ab258-e62a-45e9-8a85-66f48b7ab82b" />

When asked what to do, select `Manage Orders`.

<img width="263" height="143" alt="manage_orders" src="https://github.com/user-attachments/assets/ef0f89d8-4ce1-471e-bd84-a9ff9f1b0e43" />

The order menu is nearly identical to the requests menu.

<img width="849" height="178" alt="select_order" src="https://github.com/user-attachments/assets/65428dd7-bced-4d6b-9e2f-b62b0250a3c2" />

When managing orders, depending on the order status, there are four options: `Finish Order`, `Deliver Order`, `Remove Order`, and `back`. Back returns to the list of orders.

<img width="1172" height="418" alt="manager_approve_task" src="https://github.com/user-attachments/assets/ee1add67-2c88-4f4b-9acd-1f7d4cd188b4" />

### Approving Tasks

Each order contains a series of tasks. Employees can start, join, leave, or finish a task, just like an order. Once a task is finished, it is sent to a manager to review before the next task in the series is available.

To approve a task, select a task, then “Approve Task”. Each task must be approved before the next one is available to employees, and all tasks must be approved before employees can send the order for final approval.

<img width="1172" height="418" alt="manager_approve_task" src="https://github.com/user-attachments/assets/a23680a9-9b88-4967-9e29-1006fbacaa0c" />

### Data Handling Instructions (Managers)

Depending on the type of order, there may be additional instructions involving proper handling of data. If an order has this, it will be indicated in the rightmost column of the order queue.

<img width="763" height="330" alt="order_queue_additional_instructions" src="https://github.com/user-attachments/assets/0fa4652b-153e-4066-b4b2-d6b931ea2af4" />

When viewing the order, the additional instructions will be listed.

<img width="1004" height="499" alt="additional_instructions" src="https://github.com/user-attachments/assets/c7250d56-e4ff-4358-9d5a-5da7ee177f94" />

### Finish Order

When one or more employees finish an order, it gets sent for a manager to review one last time. `Finish Order` changes the status of an order from `waiting approval` to `finished`, which lets the customer know their device is ready to be picked up. `Remove Order` deletes an order at any given time.

<img width="1054" height="373" alt="manager_finish_order" src="https://github.com/user-attachments/assets/c882d94f-d11c-481c-b904-b782fbf269bd" />

### Deliver Order

After a manager approves an order is complete, the menu shows the option `Deliver Order` to indicate that the device needs to be returned to the customer. After this happens, the manager selects `Deliver Order`, and the order is deleted from the system.

<img width="1041" height="443" alt="manager_deliver_order" src="https://github.com/user-attachments/assets/446c7a53-404c-460b-b61a-7165010d9491" />

### Sorting Orders (Managers)

By default, orders are sorted by their completion date ascending. To change how the orders are sorted, select `Sort Options`. From here, different sorting options are available. This includes ID, date, and name, both ascending and descending.

<img width="385" height="210" alt="sort_by" src="https://github.com/user-attachments/assets/ff22bcd7-8eb9-4221-a067-a19074fca8fe" />

### Manage Employees

When selecting a mode, select `manager`.

<img width="196" height="148" alt="select_mode_manager" src="https://github.com/user-attachments/assets/005ab258-e62a-45e9-8a85-66f48b7ab82b" />

When asked what to do, select `Manage Employees`.

<img width="265" height="144" alt="manage_employees" src="https://github.com/user-attachments/assets/c2449c2d-cee5-4de8-8b03-66c5403b6cf0" />

From here, a manager can either select an employee to remove, select “New Employee” to add a new employee, or “end” to end the program. When entering a new employee name, the system will prevent “New Employee” and “end” as valid employee names, as these would affect the logic of the UI.

<img width="645" height="323" alt="manage_employees" src="https://github.com/user-attachments/assets/cffa0c78-9132-4be9-a5dd-810dff866b99" />

## Other Notes

### Order Status

This is how the status of an order changes:

* Customer places order
* `Status: Request`
* Manager approves request
* `Status: Not Started`
* Employee starts order
* `Status: Started`
* Employee(s) finish order
* `Status: Waiting for Approval`
* Manger: Approves order
* `Status: Finished`
* Manager: Delivers order
* Order is deleted
