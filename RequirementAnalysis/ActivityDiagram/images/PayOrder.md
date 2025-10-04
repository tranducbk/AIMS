# Activity Diagram: Pay Order

```mermaid
graph TD
    Start([Customer selects order to pay]) --> CheckOrder{Order exists and pending?}
    CheckOrder -->|No| InvalidOrder[Display invalid order error]
    InvalidOrder --> End1([End])
    
    CheckOrder -->|Yes| ShowOrderDetails[Display order details and amount]
    ShowOrderDetails --> SelectPaymentMethod[Customer selects payment method]
    SelectPaymentMethod --> CheckGateway{Payment gateway available?}
    
    CheckGateway -->|No| GatewayError[Display gateway error]
    GatewayError --> SelectPaymentMethod
    
    CheckGateway -->|Yes| RedirectGateway[Redirect to payment gateway]
    RedirectGateway --> ProcessPayment[Customer completes payment]
    ProcessPayment --> GatewayResult{Gateway processes payment}
    
    GatewayResult -->|Success| UpdateOrderSuccess[Update order status to Paid]
    UpdateOrderSuccess --> RecordTransaction[Record payment transaction]
    RecordTransaction --> ClearCart[Clear customer cart]
    ClearCart --> SendConfirmation[Send payment confirmation]
    SendConfirmation --> End2([End - Success])
    
    GatewayResult -->|Failed| UpdateOrderFailed[Update order status to Failed]
    UpdateOrderFailed --> ShowPaymentError[Display payment error]
    ShowPaymentError --> End3([End - Failed])
    
    GatewayResult -->|Cancelled| ReturnToOrder[Return to order details]
    ReturnToOrder --> End4([End - Cancelled])
    
    GatewayResult -->|Timeout| ShowTimeout[Display timeout message]
    ShowTimeout --> RetryPayment[Customer can retry payment]
    RetryPayment --> RedirectGateway
    
    %% Exception flows
    RedirectGateway -.->|Network error| NetworkError[Display network error]
    NetworkError --> End5([End - Error])
    
    RecordTransaction -.->|Database error| DBError[Display database error]
    DBError --> End6([End - Error])
    
    %% Swimlanes
    classDef customer fill:#e1f5fe
    classDef system fill:#f3e5f5
    classDef gateway fill:#e8f5e8
    classDef decision fill:#fff3e0
    
    class Start,SelectPaymentMethod,ProcessPayment,RetryPayment customer
    class CheckOrder,ShowOrderDetails,UpdateOrderSuccess,UpdateOrderFailed,RecordTransaction,ClearCart,SendConfirmation,ShowPaymentError,ReturnToOrder,ShowTimeout,InvalidOrder,GatewayError,NetworkError,DBError system
    class RedirectGateway,GatewayResult gateway
    class CheckOrder,CheckGateway,GatewayResult decision
```