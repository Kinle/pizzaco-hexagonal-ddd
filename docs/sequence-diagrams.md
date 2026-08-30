# Sequence Diagrams

These diagrams reflect the actual runtime flow implemented in `src/main/java/com/pizzaco/order`.

## 1. Place order — `POST /orders`

Source: `PizzaWebController.placeOrder` → `PlaceOrderService.placeOrder` → `GetOrderService.getOrder`.

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant C as PizzaWebController
    participant P as PlaceOrderService
    participant V as OrderValidationService
    participant Eta as GoogleMapsEtaAdapter (EtaProcessor)
    participant Pricing as OrderPricingService
    participant Clock as ClockPort
    participant Order as PizzaOrder (aggregate)
    participant Pay as StripePaymentAdapter (PaymentProcessor)
    participant Store as OrderRepository (OrderStore)
    participant Jpa as OrderJpaRepository
    participant Notif as FirebaseNotificationAdapter (NotificationPort)
    participant G as GetOrderService

    Client->>C: POST /orders (OrderRequestDTO)
    C->>C: toDomainItems(request.items())
    C->>P: placeOrder(PlaceOrderCommand)

    P->>V: validate(items, deliveryAddress, customerContact)
    P->>Eta: estimateMinutes(storeAddress, deliveryAddress)
    Eta-->>P: EtaMinutes(30)
    P->>Pricing: calculateSubtotal(items)
    Pricing-->>P: subtotal

    P->>Clock: now()
    Clock-->>P: placedAt
    P->>Order: PizzaOrder.submitted(...) pricing draft
    Order-->>P: pricingDraft

    P->>Pricing: calculateDeliveryFee(pricingDraft, distanceMiles)
    Pricing-->>P: deliveryFee
    P->>Order: PizzaOrder.rehydrate(subtotal, fee, total)
    Order-->>P: submittedOrder

    P->>Pay: processPayment(customerId, total)
    Pay-->>P: PaymentResult(success, paymentReference)

    alt payment failed
        P-->>C: throw PaymentFailedException
        C-->>Client: error via GlobalExceptionHandler
    else payment succeeded
        P->>Order: submittedOrder.confirm(PaymentReference)
        Order-->>P: confirmedOrder (Confirmed)
        P->>Store: save(confirmedOrder)
        Store->>Jpa: save(OrderEntity)
        Jpa-->>Store: persisted
        P->>Notif: notifyCustomer(contact, "Order confirmed. ETA: ...")
        Notif-->>P: NotificationResult
        P-->>C: PlaceOrderResult(orderId, status, total, eta, paymentRef)

        C->>G: getOrder(result.orderId())
        G->>Store: findById(orderId)
        Store->>Jpa: findById(uuid)
        Jpa-->>Store: OrderEntity
        Store-->>G: PizzaOrder
        G-->>C: OrderView
        C-->>Client: 201 Created (OrderResponseDTO)
    end
```

## 2. Get order — `GET /orders/{orderId}`

Source: `PizzaWebController.getOrder` → `GetOrderService.getOrder`.

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant C as PizzaWebController
    participant G as GetOrderService
    participant Store as OrderRepository (OrderStore)
    participant Jpa as OrderJpaRepository

    Client->>C: GET /orders/{orderId}
    C->>G: getOrder(new OrderId(orderId))
    G->>Store: findById(orderId)
    Store->>Jpa: findById(uuid)

    alt not found
        Jpa-->>Store: Optional.empty()
        Store-->>G: Optional.empty()
        G-->>C: throw OrderNotFoundException
        C-->>Client: error via GlobalExceptionHandler
    else found
        Jpa-->>Store: OrderEntity
        Store->>Store: toModel(entity) maps items JSON
        Store-->>G: PizzaOrder
        G-->>C: OrderView
        C-->>Client: 200 OK (OrderResponseDTO)
    end
```

## 3. Progress order — `POST /orders/{orderId}/progress`

Source: `PizzaWebController.progressOrder` → `ProgressOrderService.progressOrder` → `GetOrderService.getOrder`.

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant C as PizzaWebController
    participant Pr as ProgressOrderService
    participant Store as OrderRepository (OrderStore)
    participant Jpa as OrderJpaRepository
    participant Order as PizzaOrder (aggregate)
    participant Notif as FirebaseNotificationAdapter (NotificationPort)
    participant G as GetOrderService

    Client->>C: POST /orders/{orderId}/progress (targetStatus)
    C->>Pr: progressOrder(ProgressOrderCommand)
    Pr->>Store: findById(orderId)
    Store->>Jpa: findById(uuid)
    Jpa-->>Store: OrderEntity
    Store-->>Pr: PizzaOrder or empty (OrderNotFoundException)

    Pr->>Order: transition(target) startBaking / markReadyForDelivery / markOutForDelivery / markDelivered / cancel
    Order-->>Pr: progressed order

    Pr->>Store: save(progressed)
    Store->>Jpa: save(OrderEntity)

    opt status == OutForDelivery
        Pr->>Notif: notifyCustomer(contact, "Order is out for delivery.")
    end
    opt status == Delivered
        Pr->>Notif: notifyCustomer(contact, "Order delivered. Enjoy your pizza!")
    end

    Pr-->>C: ProgressOrderResult(orderId, status)
    C->>G: getOrder(orderId)
    G->>Store: findById(orderId)
    Store-->>G: PizzaOrder
    G-->>C: OrderView
    C-->>Client: 200 OK (OrderResponseDTO)
```
