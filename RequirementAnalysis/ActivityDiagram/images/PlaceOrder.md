# Activity Diagram - Place Order (Customer)

```mermaid
graph TD
    Start([Customer request place order]) --> Login{Is customer logged in?}
    Login -->|No| LoginPage[Show login page]
    LoginPage --> LoginAction[Customer enters credentials]
    LoginAction --> ValidateLogin{Validate credentials}
    ValidateLogin -->|Invalid| LoginError[Show login error]
    LoginError --> LoginPage
    ValidateLogin -->|Valid| CheckCart[Check shopping cart]
    Login -->|Yes| CheckCart
    
    CheckCart --> CartEmpty{Cart is empty?}
    CartEmpty -->|Yes| EmptyCartMsg[Show empty cart message]
    EmptyCartMsg --> End1([End - No order placed])
    CartEmpty -->|No| ValidateItems[Validate cart items]
    
    ValidateItems --> CheckStock[Check stock quantity for each item]
    CheckStock --> StockSufficient{Stock sufficient?}
    StockSufficient -->|No| InsufficientStock[Show insufficient stock message]
    InsufficientStock --> UpdateCart[Update cart or remove items]
    UpdateCart --> CheckCart
    
    StockSufficient -->|Yes| CalculateTotal[Calculate order total]
    CalculateTotal --> ShowOrderSummary[Show order summary]
    ShowOrderSummary --> ConfirmOrder{Customer confirms order?}
    ConfirmOrder -->|No| End2([End - Order cancelled])
    ConfirmOrder -->|Yes| CreateOrder[Create order record]
    
    CreateOrder --> UpdateStock[Update stock quantities]
    UpdateStock --> GenerateInvoice[Generate invoice]
    GenerateInvoice --> SendConfirmation[Send order confirmation email]
    SendConfirmation --> ShowSuccess[Show order success message]
    ShowSuccess --> End3([End - Order placed successfully])
    
    classDef startEnd fill:#e1f5fe
    classDef decision fill:#fff3e0
    classDef process fill:#f3e5f5
    classDef error fill:#ffebee
    
    class Start,End1,End2,End3 startEnd
    class Login,CartEmpty,ValidateLogin,StockSufficient,ConfirmOrder decision
    class LoginPage,LoginAction,CheckCart,ValidateItems,CheckStock,CalculateTotal,ShowOrderSummary,CreateOrder,UpdateStock,GenerateInvoice,SendConfirmation,ShowSuccess process
    class LoginError,EmptyCartMsg,InsufficientStock,UpdateCart error
```

## Swimlanes:
- **Customer**: Customer request place order, Customer enters credentials, Customer confirms order
- **AIMS Software**: All other activities

## Key Decision Points:
1. **Login Check**: Determines if customer needs to authenticate
2. **Cart Empty Check**: Validates if cart has items to order
3. **Stock Sufficient Check**: Ensures items are available
4. **Order Confirmation**: Final customer approval

## Parallel Processes:
- Update stock quantities and generate invoice can run in parallel
- Send confirmation email can run parallel with showing success message