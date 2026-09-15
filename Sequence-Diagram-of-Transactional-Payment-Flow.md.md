```mermaid
sequenceDiagram
    autonumber
    actor Client as "Web Browser (Client)"
    participant Route as "routes/web.php"
    participant Mid as "Middleware (auth)"
    participant Req as "StorePaymentRequest"
    participant Ctrl as "PaymentController (store)"
    participant MOrder as "Model: Order"
    participant MPay as "Model: Payment"
    participant DB as "Database (SQL)"
    participant View as "Blade (payments.show)"

    Client->>Route: POST /orders/15/payment + Form Data
    Route->>Mid: Verify active authenticated session
    Mid->>Req: Validate payment payload rules
    Req->>Ctrl: Pass validated data to store() action
    
    activate Ctrl
    Ctrl->>MOrder: Order::findOrFail(15)
    MOrder->>DB: SELECT * FROM orders WHERE id = 15;
    DB-->>MOrder: Order record returned
    MOrder-->>Ctrl: Order instance ($order)

    Ctrl->>MPay: Payment::create(...)
    MPay->>DB: INSERT INTO payments (...) VALUES (...)
    DB-->>MPay: Created record (Generated ID)
    MPay-->>Ctrl: Payment instance ($payment)

    Ctrl->>MOrder: update status_id = 2 (Paid)
    MOrder->>DB: UPDATE orders SET status_id = 2 WHERE id = 15;

    Ctrl->>View: view('payments.show', data)
    activate View
    Note over View: Blade compiles template into plain HTML5
    View-->>Ctrl: Rendered plain HTML document
    deactivate View

    Ctrl-->>Client: HTTP 200 OK (Payment confirmation page)
    deactivate Ctrl
```