# Activity Diagram - Pay Order

```mermaid
graph TD
    Start([Customer initiates payment]) --> CheckOrder{Order exists and unpaid?}
    CheckOrder -->|No| InvalidOrder[Show invalid order message]
    InvalidOrder --> End1([End - Payment failed])
    CheckOrder -->|Yes| ShowPaymentOptions[Show payment options]
    
    ShowPaymentOptions --> SelectMethod{Customer selects payment method}
    SelectMethod -->|Credit Card| CreditCardFlow[Process credit card payment]
    SelectMethod -->|Bank Transfer| BankTransferFlow[Process bank transfer]
    SelectMethod -->|Cash on Delivery| CODFlow[Process COD payment]
    
    CreditCardFlow --> ValidateCard[Validate credit card information]
    ValidateCard --> CardValid{Card information valid?}
    CardValid -->|No| CardError[Show card error message]
    CardError --> ShowPaymentOptions
    CardValid -->|Yes| ProcessPayment[Process payment with bank]
    
    BankTransferFlow --> ShowBankInfo[Show bank account information]
    ShowBankInfo --> WaitTransfer[Wait for bank transfer confirmation]
    WaitTransfer --> TransferReceived{Transfer received?}
    TransferReceived -->|No| TransferTimeout[Show transfer timeout message]
    TransferTimeout --> ShowPaymentOptions
    TransferReceived -->|Yes| ProcessPayment
    
    CODFlow --> CODConfirmation[Confirm COD payment method]
    CODConfirmation --> ProcessPayment
    
    ProcessPayment --> PaymentResult{Payment successful?}
    PaymentResult -->|No| PaymentFailed[Show payment failed message]
    PaymentFailed --> ShowPaymentOptions
    PaymentResult -->|Yes| UpdateOrderStatus[Update order status to paid]
    
    UpdateOrderStatus --> GenerateReceipt[Generate payment receipt]
    GenerateReceipt --> SendReceipt[Send receipt to customer]
    SendReceipt --> NotifyWarehouse[Notify warehouse for processing]
    NotifyWarehouse --> ShowSuccess[Show payment success message]
    ShowSuccess --> End2([End - Payment completed])
    
    classDef startEnd fill:#e1f5fe
    classDef decision fill:#fff3e0
    classDef process fill:#f3e5f5
    classDef error fill:#ffebee
    classDef parallel fill:#e8f5e8
    
    class Start,End1,End2 startEnd
    class CheckOrder,SelectMethod,CardValid,TransferReceived,PaymentResult decision
    class ShowPaymentOptions,CreditCardFlow,BankTransferFlow,CODFlow,ValidateCard,ShowBankInfo,WaitTransfer,CODConfirmation,ProcessPayment,UpdateOrderStatus,GenerateReceipt,SendReceipt,NotifyWarehouse,ShowSuccess process
    class InvalidOrder,CardError,TransferTimeout,PaymentFailed error
    class SendReceipt,NotifyWarehouse parallel
```

## Swimlanes:
- **Customer**: Customer initiates payment, Customer selects payment method, Customer enters card info
- **AIMS Software**: Order validation, payment processing, status updates
- **Bank System**: Card validation, payment processing
- **Warehouse**: Order processing notification

## Key Decision Points:
1. **Order Validation**: Ensures order exists and is unpaid
2. **Payment Method Selection**: Determines payment flow
3. **Card Validation**: Validates credit card information
4. **Transfer Confirmation**: Waits for bank transfer
5. **Payment Result**: Determines if payment was successful

## Parallel Processes:
- Send receipt and notify warehouse can run simultaneously
- Multiple payment methods can be processed in parallel branches