# Activity Diagram: Pay Order by Credit Card

```mermaid
graph TD
    Start([Customer selects order to pay]) --> CheckOrder{Order exists and pending?}
    CheckOrder -->|No| InvalidOrder[Display invalid order error]
    InvalidOrder --> End1([End])
    
    CheckOrder -->|Yes| ShowOrderDetails[Display order details and amount]
    ShowOrderDetails --> SelectCreditCard[Customer selects Credit Card payment]
    SelectCreditCard --> CheckVNPay{VNPay gateway available?}
    
    CheckVNPay -->|No| GatewayError[Display gateway error]
    GatewayError --> SelectCreditCard
    
    CheckVNPay -->|Yes| RedirectVNPay[Redirect to VNPay credit card page]
    RedirectVNPay --> EnterCardInfo[Customer enters credit card information]
    EnterCardInfo --> ValidateCardInfo{VNPay validates card info}
    
    ValidateCardInfo -->|Invalid| ShowCardError[Display card validation error]
    ShowCardError --> EnterCardInfo
    
    ValidateCardInfo -->|Valid| ConfirmAmount[Customer confirms payment amount]
    ConfirmAmount --> ProcessWithProvider[VNPay processes with credit card provider]
    ProcessWithProvider --> ProviderResult{Credit card provider response}
    
    ProviderResult -->|Authorized| UpdateOrderSuccess[Update order status to Paid]
    UpdateOrderSuccess --> RecordTransaction[Record payment transaction with card details]
    RecordTransaction --> ClearCart[Clear customer cart]
    ClearCart --> SendConfirmation[Send payment confirmation]
    SendConfirmation --> End2([End - Success])
    
    ProviderResult -->|Insufficient Funds| ShowInsufficientFunds[Display insufficient funds error]
    ShowInsufficientFunds --> TryDifferentCard[Customer can try different card]
    TryDifferentCard --> EnterCardInfo
    
    ProviderResult -->|Card Declined| ShowDeclined[Display card declined message]
    ShowDeclined --> TryDifferentCard
    
    ProviderResult -->|Expired Card| ShowExpired[Display expired card error]
    ShowExpired --> TryDifferentCard
    
    ProviderResult -->|Fraud Detected| ShowFraud[Display fraud detection message]
    ShowFraud --> ContactBank[Customer must contact bank]
    ContactBank --> End3([End - Fraud])
    
    ProviderResult -->|Timeout| ShowTimeout[Display timeout message]
    ShowTimeout --> RetryPayment[Customer can retry payment]
    RetryPayment --> RedirectVNPay
    
    %% Exception flows
    RedirectVNPay -.->|Network error| NetworkError[Display network error]
    NetworkError --> End4([End - Error])
    
    RecordTransaction -.->|Database error| DBError[Display database error]
    DBError --> End5([End - Error])
    
    %% Parallel processes
    UpdateOrderSuccess --> Fork1[Fork]
    Fork1 --> RecordTransaction
    Fork1 --> SendEmail[Send confirmation email]
    SendEmail --> Join1[Join]
    RecordTransaction --> Join1
    Join1 --> ClearCart
    
    %% Swimlanes
    classDef customer fill:#e1f5fe
    classDef system fill:#f3e5f5
    classDef vnpay fill:#e8f5e8
    classDef provider fill:#fff8e1
    classDef decision fill:#fff3e0
    
    class Start,SelectCreditCard,EnterCardInfo,ConfirmAmount,TryDifferentCard,ContactBank,RetryPayment customer
    class CheckOrder,ShowOrderDetails,UpdateOrderSuccess,RecordTransaction,ClearCart,SendConfirmation,SendEmail,InvalidOrder,GatewayError,NetworkError,DBError system
    class RedirectVNPay,ValidateCardInfo,ProcessWithProvider vnpay
    class ProviderResult provider
    class CheckOrder,CheckVNPay,ValidateCardInfo,ProviderResult decision
```