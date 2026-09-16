# Wiki: Interesting Features

This page documents the four main features of the **JeWeblryStore** project, detailing their purpose, the logic behind them, and their exact location in the source code.

---

## 1. Search by Category and Name
Allows users to filter and find specific jewels within the store's catalog, either by their name (full or partial) or by category (a dropdown menu displays the existing categories on the page for the user to choose an option), optimizing the user experience when browsing the inventory.

*   **Model:** `app/Models/Jewel.php `
*   **Exact line:** `[202]` (`scopeSearch` method)
*   **View:** `resources/views/jewels/index.blade.php`
*   **Exact line:** `[14]` (search `<form>`)
*   **Controller:** `app/Http/Controllers/JewelController.php`
*   **Exact line:** `[16]` (`index` method)

## 2. Shopping Cart (Session)
Handles the logic to add or remove jewels from the cart using session variables (`session()->put('cart', [...])`). This feature is dynamic and doesn't require interacting with a database table until the user decides to pay. Upon *checkout*, the entire content of the cart is converted into an `Order` entity with its corresponding `OrderItem`s.

*   **File:** `app/Http/Controllers/CartController.php`
*   **Exact line:** `[105 , 49]` (Add and remove methods)

## 3. Top 3 Best-Selling Jewels
Displays the three jewels with the highest sales volume on the public view (home page). Its implementation requires a database query that groups `OrderItem` model records by `jewel_id`, sums the total quantities sold, sorts the results in descending order, and applies a limit of 3.

*   **File:** `app/Http/Controllers/HomeController.php`
*   **Exact line:** `[10]` (`index` method)

## 4. Purchase History
Allows authenticated users to view their past purchases. It uses the MVC architecture where an `Order` has a `hasMany` relationship with `OrderItem`, and each `OrderItem` belongs (`belongsTo`) to an `Order` and a `Jewel`, thus displaying the complete detail of each transaction.

*   **File:** `app/Http/Controllers/OrderController.php`
*   **Exact line:** `[16]` (`index` method for authenticated users)

---
*Documentation generated for the internal architecture of JeWeblryStore.*