# Activity Diagram - Pay Order by Credit Card

```mermaid
graph TD
    Start([Customer selects credit card payment]) --> ShowCardForm[Show credit card input form]
    ShowCardForm --> EnterCardInfo[Customer enters card information]
    EnterCardInfo --> ValidateCardFormat[Validate card number format]
    
    ValidateCardFormat --> FormatValid{Format valid?}
    FormatValid -->|No| FormatError[Show format error message]
    FormatError --> ShowCardForm
    FormatValid -->|Yes| ValidateExpiry[Validate expiry date]
    
    ValidateExpiry --> ExpiryValid{Expiry date valid?}
    ExpiryValid -->|No| ExpiryError[Show expiry error message]
    ExpiryError --> ShowCardForm
    ExpiryValid -->|Yes| ValidateCVV[Validate CVV code]
    
    ValidateCVV --> CVVValid{CVV valid?}
    CVVValid -->|No| CVVError[Show CVV error message]
    CVVError --> ShowCardForm
    CVVValid -->|Yes| ValidateCardHolder[Validate cardholder name]
    
    ValidateCardHolder --> HolderValid{Cardholder name valid?}
    HolderValid -->|No| HolderError[Show cardholder error message]
    HolderError --> ShowCardForm
    HolderValid -->|Yes| CheckCardBalance[Check card balance]
    
    CheckCardBalance --> BalanceSufficient{Balance sufficient?}
    BalanceSufficient -->|No| InsufficientBalance[Show insufficient balance message]
    InsufficientBalance --> ShowCardForm
    BalanceSufficient -->|Yes| ProcessPayment[Process payment with bank]
    
    ProcessPayment --> BankResponse{Bank response}
    BankResponse -->|Approved| PaymentApproved[Payment approved]
    BankResponse -->|Declined| PaymentDeclined[Payment declined]
    BankResponse -->|Error| BankError[Bank processing error]
    
    PaymentApproved --> UpdateOrderStatus[Update order status to paid]
    UpdateOrderStatus --> GenerateReceipt[Generate payment receipt]
    GenerateReceipt --> SendReceipt[Send receipt to customer]
    SendReceipt --> NotifyWarehouse[Notify warehouse]
    NotifyWarehouse --> ShowSuccess[Show payment success message]
    ShowSuccess --> End1([End - Payment successful])
    
    PaymentDeclined --> ShowDeclined[Show payment declined message]
    ShowDeclined --> RetryPayment{Customer wants to retry?}
    RetryPayment -->|Yes| ShowCardForm
    RetryPayment -->|No| End2([End - Payment cancelled])
    
    BankError --> ShowError[Show bank error message]
    ShowError --> RetryPayment
    
    classDef startEnd fill:#e1f5fe
    classDef decision fill:#fff3e0
    classDef process fill:#f3e5f5
    classDef error fill:#ffebee
    classDef success fill:#e8f5e8
    
    class Start,End1,End2 startEnd
    class FormatValid,ExpiryValid,CVVValid,HolderValid,BalanceSufficient,BankResponse,RetryPayment decision
    class ShowCardForm,EnterCardInfo,ValidateCardFormat,ValidateExpiry,ValidateCVV,ValidateCardHolder,CheckCardBalance,ProcessPayment,UpdateOrderStatus,GenerateReceipt,SendReceipt,NotifyWarehouse,ShowSuccess process
    class FormatError,ExpiryError,CVVError,HolderError,InsufficientBalance,PaymentDeclined,BankError,ShowDeclined,ShowError error
    class PaymentApproved success
```

## Swimlanes:
- **Customer**: Customer selects credit card payment, Customer enters card information, Customer wants to retry
- **AIMS Software**: Card validation, payment processing, order updates
- **Bank System**: Card balance check, payment processing, bank response

## Key Decision Points:
1. **Card Format Validation**: Ensures card number follows correct format
2. **Expiry Date Validation**: Checks if card is not expired
3. **CVV Validation**: Validates security code
4. **Cardholder Validation**: Ensures name is provided
5. **Balance Check**: Verifies sufficient funds
6. **Bank Response**: Determines payment outcome
7. **Retry Decision**: Allows customer to retry failed payment

## Alternative Flows:
- **Card Format Error**: Return to card input form
- **Expired Card**: Show expiry error and return to form
- **Invalid CVV**: Show CVV error and return to form
- **Insufficient Balance**: Show balance error and return to form
- **Payment Declined**: Allow retry or cancel
- **Bank Error**: Handle technical errors

## Exception Handling:
- Network timeout during bank communication
- Invalid bank response format
- Card blocked or restricted