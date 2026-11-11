## Class Diagram

[![JeWeblryStore — Class Diagram](https://github.com/user-attachments/assets/f400aee7-f8ec-454c-82ec-51d19dfdb007)](https://github.com/user-attachments/assets/f400aee7-f8ec-454c-82ec-51d19dfdb007)

*Click the image to open it in full size.*

The class diagram models the core domain of the **JeWeblryStore** platform following the course's strict MVC and encapsulation rules. Each model exposes private attributes through explicit getters and setters, and relationships are navigated via dedicated getter methods. The main entities are **User**, **Order**, **OrderItem**, **Payment**, **Jewel**, **Category** and **Status**. A **User** places many **Orders**; each **Order** contains many **OrderItems** and has exactly one **Payment** (one-to-one). Every **OrderItem** references one **Jewel**, and each **Jewel** belongs to one **Category**. The **Status** entity acts as a shared catalog: **User**, **Order**, **Payment**, **Jewel** and **Category** each reference exactly one **Status** (mandatory, `status_id` is NOT NULL), while a single Status can be reused by many records. The `isActive()` / `scopeActive()` behavior is shared by the entities that expose activation state.

