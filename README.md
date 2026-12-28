# Restaurant POS & Kitchen Display System
## Project Brief and Scope Reference

**Document purpose:** Preserve the agreed business problem, proposed solution, requirements, scope boundaries, and project outline. From this point onward, implementation discussions can focus on the technical design and development of the software.

**Working title:** Restaurant POS & Kitchen Display System  
**Short name:** RestoFlow (working name; may be changed later)  
**Document status:** Agreed initial scope; technical implementation decisions remain open.

---

## 1. Business problem

A restaurant needs a simple way to take customer orders at the counter and coordinate preparation across multiple kitchen stations.

Different menu items are prepared by different stations. Kitchen staff at each station need to see the items assigned to them and mark those items as completed. Counter staff need a central view showing the progress of each customer order.

The system should replace an informal or paper-based flow with a connected POS, station-specific Kitchen Display Systems (KDS), and a central desk dashboard.

This is a focused portfolio project, not a complete commercial restaurant-management product.

## 2. Proposed solution

Build one integrated restaurant ordering and kitchen coordination application with three primary interfaces:

1. **Counter POS** — staff create customer orders, select menu items, choose available customizations, and submit orders.
2. **Station-specific KDS** — each kitchen station has its own KDS view showing only the order items assigned to that station. Staff mark those items as done when preparation is complete.
3. **Desk dashboard** — counter staff monitor each order and see the completion status of its individual items. When all items in an order are marked done by their respective stations, the whole order is automatically marked done.

These are interfaces/modules of the same system. The initial design is a single application with a shared backend and database, not separate POS and KDS products or microservices.

## 3. Restaurant setup and menu rules

- The restaurant has one menu.
- The menu contains individual menu items.
- Each menu item is assigned to one specific kitchen station.
- Each station is responsible for preparing its assigned menu items.
- Menu items may have predefined customization options.
- Customizations are simple selectable options, such as checkbox choices:
  - Extra cheese
  - No onion
  - Extra sugar
  - Other options configured for the relevant item
- There are **no combo meals** in the agreed scope.
- There is no need for combo decomposition, composite menu products, or complex routing.
- A menu item is routed to its assigned station. The selected customizations accompany the item so the kitchen can see the customer's instructions.

## 4. Core order workflow

1. A customer places an order at the counter.
2. Counter staff use the POS to select menu items, quantities, and any available customizations.
3. The POS submits the order.
4. The system immediately makes each order item available on the KDS of the station assigned to that menu item.
5. Each station sees the items it is responsible for preparing.
6. When preparation of an item is complete, station staff mark that item as done on their KDS.
7. The desk dashboard updates the status of the corresponding item.
8. The overall order remains in progress while at least one item is not done.
9. Once every item belonging to the order has been marked done by its station, the system automatically marks the whole order as done.

### Example

A restaurant has three stations:

- **Grill:** Burger, Sandwich
- **Drinks:** Coffee, Juice
- **Bakery:** Cake, Brownie

A customer places this order:

| Item | Quantity | Customizations | Assigned station |
|---|---:|---|---|
| Burger | 2 | Extra cheese, No onion | Grill |
| Coffee | 1 | Extra sugar | Drinks |
| Brownie | 2 | None | Bakery |

The system routes the burger item to the Grill KDS, the coffee item to the Drinks KDS, and the brownie item to the Bakery KDS.

If Grill and Bakery mark their items done but Drinks has not, the desk dashboard shows two completed items and one outstanding item. The order remains in progress. When Drinks marks the coffee item done, all items are complete and the overall order becomes done.

## 5. Core business rules

1. Every menu item belongs to one kitchen station.
2. An order can contain items assigned to different stations.
3. Each order item has its own preparation status.
4. An order item is displayed on the KDS belonging to its assigned station.
5. A station updates the preparation status of its assigned items.
6. The desk dashboard reflects item-level status changes.
7. The overall order status is derived from the statuses of its items:
   - If one or more items are not done, the order is not done.
   - If all items are done, the order is done.
8. The system should retain the selected customizations with the relevant ordered item so the kitchen sees the choices made at the POS.
9. The POS should send the order to the relevant station KDS views immediately after submission.

**Important modelling distinction:** An order and an order item are not the same thing. Preparation progress is tracked per order item; the overall order completion is determined from all its items.

## 6. Functional modules

### 6.1 Menu management

- Manage menu items and categories.
- Assign each menu item to a kitchen station.
- Configure predefined customization options for menu items.
- Manage the available kitchen stations.

### 6.2 POS

- Display the restaurant menu.
- Allow staff to select menu items and quantities.
- Present the predefined customization options for an item.
- Create and submit customer orders.
- Make submitted orders available to the relevant station KDS views.

### 6.3 Order management

- Store customer orders and their items.
- Associate each ordered item with its menu item and assigned station.
- Preserve the selected customizations.
- Track each item's preparation status.
- Determine the overall order status from its items.

### 6.4 Station-specific KDS

- Identify the station associated with the KDS view.
- Display incoming order items assigned to that station.
- Show quantities and selected customizations.
- Allow station staff to mark their items done.
- Ensure a station only updates items assigned to it.

### 6.5 Desk dashboard

- Display active orders.
- Show the items belonging to each order.
- Show each item's completion status.
- Reflect station updates.
- Show when an entire order becomes done.

### 6.6 User management

- Provide staff accounts and authentication.
- Support appropriate roles or permissions for counter staff, kitchen staff, and administrators.
- Restrict station staff to the relevant station's work and actions.

## 7. Explicit scope boundaries

The goal is a small, understandable, polished demonstration of the core workflow. The following are intentionally excluded from the initial scope:

- Multiple restaurant branches.
- Combo meals or bundled products.
- Dynamic routing or assigning an item to multiple stations.
- Delivery-platform integrations.
- Table reservations or table-service management.
- Customer loyalty programmes.
- Self-service kiosks or customer mobile applications.
- Physical POS hardware, printers, barcode scanners, or kitchen hardware integrations.
- Real payment gateway integration.
- Complex inventory, supplier, or procurement management.
- Advanced analytics and business intelligence.
- Microservices or distributed service architecture.

Do not add these features unless a later, explicit scope decision makes them necessary.

## 8. Project development outline

The following is a proposed implementation sequence, not a commitment to a particular code structure or technology beyond the current project direction.

1. **Requirements and domain modelling**
   - Confirm entities, relationships, statuses, and business rules.
   - Model menu items, stations, customization options, orders, and order items.

2. **Application foundation**
   - Set up the backend project and database.
   - Establish configuration, project structure, and development workflow.

3. **Menu and station management**
   - Implement menu categories and items.
   - Implement station configuration and item-to-station assignment.
   - Implement predefined customization options.

4. **POS and order creation**
   - Build the order-entry workflow.
   - Support quantities and item customizations.
   - Persist and submit orders.

5. **Order-item routing**
   - Make each submitted order item available to its assigned station.
   - Ensure the order and its items are represented consistently.

6. **Station-specific KDS**
   - Build a KDS view for a selected station.
   - Display only that station's assigned items.
   - Allow staff to mark items done.

7. **Central desk dashboard**
   - Display orders and item-level progress.
   - Update the dashboard when station staff complete items.
   - Derive overall order completion from all order items.

8. **Authentication and authorization**
   - Implement staff authentication.
   - Enforce counter, kitchen-station, and administrative permissions.

9. **Quality and delivery**
   - Add meaningful automated tests.
   - Handle validation and errors.
   - Review data consistency and performance.
   - Document and deploy the application.

## 9. Project quality expectations

Although the scope is intentionally limited, the finished project should be polished and coherent:

- The full POS-to-KDS-to-dashboard workflow should work reliably.
- Interfaces should be clear and usable for their intended roles; the KDS prioritizes readability and quick status updates over elaborate visual design.
- Business rules should be enforced by the backend, not only by the frontend.
- Data should remain consistent when orders and item statuses change.
- The implementation should include appropriate validation, error handling, and automated tests.
- The project should be documented well enough for another developer or interviewer to understand its purpose and operation.

## 10. Agreed project principles

- Keep the business scope small and focused.
- Prioritize understanding the software and its engineering decisions over adding features.
- Do not introduce technology merely to make the project sound advanced.
- Use a conventional shared backend for the POS, KDS, and dashboard at the outset.
- Treat real-time updates as part of the intended experience; the technical mechanism will be decided during implementation.
- Keep business requirements separate from technical implementation decisions.

---

## 11. One-sentence project summary

A restaurant order management system in which counter staff create customized orders through a POS, each order item is automatically routed to the KDS of its assigned kitchen station, and a central desk dashboard tracks item-level preparation until every item is done and the overall order is marked complete.
