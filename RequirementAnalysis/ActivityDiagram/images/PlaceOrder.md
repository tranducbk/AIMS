# Activity Diagram: Place Order (Customer)

```mermaid
graph TD
    Start([Customer requests place order]) --> CheckCart{Check cart contents}
    CheckCart -->|Cart empty| EmptyCart[Display empty cart message]
    EmptyCart --> End1([End])
    
    CheckCart -->|Cart has items| CheckStock[Check item availability]
    CheckStock --> StockCheck{All items available?}
    
    StockCheck -->|No| ShowUnavailable[Display unavailable items]
    ShowUnavailable --> RemoveItems[Customer removes unavailable items]
    RemoveItems --> CheckStock
    
    StockCheck -->|Yes| ShowOrderSummary[Display order summary]
    ShowOrderSummary --> EnterDeliveryInfo[Customer enters delivery information]
    EnterDeliveryInfo --> ValidateInfo{Validate delivery info}
    
    ValidateInfo -->|Invalid| ShowValidationError[Display validation error]
    ShowValidationError --> EnterDeliveryInfo
    
    ValidateInfo -->|Valid| CalculateShipping[Calculate shipping fees]
    CalculateShipping --> CreateOrder[Create order with cart items]
    CreateOrder --> GenerateInvoice[Generate invoice]
    GenerateInvoice --> ClearCart[Clear customer cart]
    ClearCart --> ShowConfirmation[Display order confirmation]
    ShowConfirmation --> End2([End - Success])
    
    %% Exception flows
    CheckStock -.->|Database error| DBError[Display database error]
    DBError --> End3([End - Error])
    
    CreateOrder -.->|System timeout| TimeoutError[Display timeout error]
    TimeoutError --> End4([End - Error])
    
    %% Swimlanes
    classDef customer fill:#e1f5fe
    classDef system fill:#f3e5f5
    classDef decision fill:#fff3e0
    
    class Start,EmptyCart,ShowUnavailable,RemoveItems,EnterDeliveryInfo,ShowValidationError,ShowConfirmation customer
    class CheckCart,CheckStock,ShowOrderSummary,ValidateInfo,CalculateShipping,CreateOrder,GenerateInvoice,ClearCart,DBError,TimeoutError system
    class StockCheck,ValidateInfo decision
```