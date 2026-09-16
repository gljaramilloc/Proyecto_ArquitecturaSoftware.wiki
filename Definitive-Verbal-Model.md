## General Description

JeWeblryStore is a generic jewelry ecommerce platform that allows users to browse a catalog of products organized by categories, add them to a shopping cart, and complete the purchase by registering the corresponding payment. The system keeps a history of each user's purchases and offers an administrative panel for inventory management.

## Scope

The project covers the complete online purchase cycle:

**Catalog and navigation:** users can browse the available jewels, filter them by category, and search for them by name.
**Shopping cart:** users add and remove products from their cart before confirming the purchase, without needing to create an order until the moment of checkout.
**Order management:** upon completing checkout, the cart's content is converted into a formal order, made up of one or more order items, each associated with a specific jewel and its quantity.
Payments: each order can have a single associated payment record, with its method, amount, date, and status.
**Purchase history:** authenticated users can view their past orders, along with the detail of the purchased products and the status of their payment.
**Administration:** a user with an administrator role can manage the catalog (create, edit, and deactivate categories and jewels) from a separate section of the application.
**Authentication:** the system distinguishes between authenticated users and visitors, restricting purchase actions and profile management to those with an active account.

Out of scope for this deliverable: actual payment processing with external gateways, shipping and logistics, and product reviews or ratings.

## Actors Involved
**End user (customer):** any person who browses the catalog, registers, logs in, manages their profile, makes purchases, and views their order history.
Administrator: user with elevated permissions responsible for keeping the product catalog (categories and jewels) up to date, on which end users' purchases depend.
Benefit of the Proposal

JeWeblryStore offers a simple, functional solution for a jewelry business to operate an online store without depending on **third-party platforms:** it directly controls its catalog, its categories, and the record of each sale. For the end user, it centralizes product browsing, purchasing, and tracking of past orders in one place, without additional friction such as complex registrations or unnecessary checkout steps.