# Multi-Data Source Transactions and Saga Pattern with Flowable

## 1. JTA and Multi-Data Source in Spring Boot

* **JTA (Java Transaction API)** provides a way to manage distributed transactions across multiple resources (databases, message brokers, etc.).
* In Spring Boot:

  * You can configure JTA providers (e.g., **Atomikos**, **Bitronix**, or **Narayana**) to handle distributed transactions.
  * Works well when you need **strong consistency** across multiple data sources in a single microservice.
* Example use case:

  * Service A updates `TableX` in `DB-X` and also `TableY` in `DB-Y` within the same service.
  * With JTA, both updates happen atomically — if one fails, both roll back.

> ⚠️ Limitation: JTA works within **one microservice boundary**. It does not extend to calls across different microservices.

---

## 2. Saga Pattern for Distributed Microservices

* For **cross-microservice transactions**, JTA is not practical.
* Instead, we use the **Saga Pattern**:

  * A long-running transaction is split into **multiple steps**.
  * Each step has a **forward action** and a **compensating action**.
  * If any step fails, compensating actions are triggered for previously completed steps.

### Orchestration vs Choreography

* **Orchestration**: A central orchestrator (e.g., Flowable) controls the execution and compensation.
* **Choreography**: Services communicate through events and handle compensations individually.

> In this design, Flowable acts as the **orchestrator**.

---

## 3. Flowable as Saga Orchestrator

* Flowable BPM engine can model business workflows as BPMN diagrams.
* Each service call is represented as a **Service Task** implemented by a **JavaDelegate**.
* **Forward path**: delegates call external services (via Feign clients, REST templates, gRPC, etc.).
* **Compensating path**: separate delegates defined in BPMN that reverse the effect (e.g., cancel order, refund payment).

### Example:

1. Service A updates `TableX`.
2. Flowable orchestrator calls Service B to update `TableY` (with additional business logic).
3. If Service B fails:

   * Flowable triggers compensation delegate for Service A (e.g., undo `TableX` update).

---

## 4. Organizing Delegates

* **Delegates should be grouped by domain context**:

  * Example: `OrderDelegates`, `PaymentDelegates`, `InventoryDelegates`.
* Each delegate is small, single-purpose, and mapped to a specific BPMN task.
* Compensating delegates are defined alongside forward delegates.

```java
@Component
public class ReserveInventoryDelegate implements JavaDelegate {
    private final InventoryClient inventoryClient;

    public void execute(DelegateExecution execution) {
        inventoryClient.reserve(...);
    }
}

@Component
public class CancelInventoryDelegate implements JavaDelegate {
    private final InventoryClient inventoryClient;

    public void execute(DelegateExecution execution) {
        inventoryClient.cancelReservation(...);
    }
}
```

---

## 5. Key Design Principles

* Use **JTA** for **multi-database transactions within a single service**.
* Use **Saga Pattern (Flowable)** for **cross-service workflows**.
* Keep Flowable as a **dedicated orchestrator service** to be reused by multiple microservices.
* Define **forward and compensating delegates** explicitly in the BPMN model.
* Keep delegates small and domain-focused to ensure reusability and maintainability.

---

## 6. Benefits

* **Consistency**: Ensures eventual consistency across microservices.
* **Flexibility**: BPMN makes workflows explicit and easy to modify.
* **Reusability**: Flowable orchestrator can serve multiple services and workflows.
* **Separation of Concerns**: Business services remain focused; Flowable manages orchestration.


## 7. Resources
* [chatGPT conversation](https://chatgpt.com/share/68b5ac02-da80-800c-97e4-162696c86603)
