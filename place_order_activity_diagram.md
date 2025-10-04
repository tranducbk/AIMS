# Place Order (Customer) - Activity Diagram

## Mermaid Activity Diagram

```mermaid
graph TD
    A["Customer clicks Place Order"] --> B["Check cart availability"]
    B --> C{"All products<br/>available?"}
    C -->|No| D["Display error:<br/>Some media not available"]
    C -->|Yes| E["Create Order from Cart"]
    E --> F["Calculate shipping fees"]
    F --> G["Process delivery information"]
    G --> H["Validate delivery info"]
    H --> I{"Delivery info<br/>valid?"}
    I -->|No| J["Display validation error"]
    I -->|Yes| K["Create Invoice"]
    K --> L["Calculate total amount<br/>(subtotal + VAT + shipping)"]
    L --> M["Initiate payment process"]
    M --> N["Generate VNPay payment URL"]
    N --> O["Redirect to payment gateway"]
    O --> P{"Payment<br/>successful?"}
    P -->|No| Q["Display payment failure"]
    P -->|Yes| R["Save payment transaction"]
    R --> S["Empty cart"]
    S --> T["Display order confirmation"]
    T --> U["End"]
    
    D --> V["Return to cart view"]
    J --> W["Return to delivery form"]
    Q --> X["Return to payment"]
    V --> U
    W --> U
    X --> U
    
    style A fill:#e1f5fe
    style U fill:#c8e6c9
    style D fill:#ffcdd2
    style J fill:#ffcdd2
    style Q fill:#ffcdd2
    style T fill:#c8e6c9
```

## Detailed Flow Description

### 1. Order Initiation
- **Customer clicks Place Order**: The customer initiates the order placement process from the cart view

### 2. Cart Validation
- **Check cart availability**: System validates that all products in the cart are available
- **All products available?**: Decision point to check if all required quantities are in stock
- If not available: Display error message and return to cart

### 3. Order Creation
- **Create Order from Cart**: Convert cart items to order items
- **Calculate shipping fees**: Generate random shipping fee based on order amount
- **Process delivery information**: Collect customer delivery details

### 4. Delivery Validation
- **Validate delivery info**: Check phone number, name, and address validity
- **Delivery info valid?**: Decision point for validation results
- If invalid: Display validation error and return to delivery form

### 5. Invoice and Payment
- **Create Invoice**: Generate invoice based on the order
- **Calculate total amount**: Sum subtotal + VAT + shipping fees
- **Initiate payment process**: Start VNPay payment integration
- **Generate VNPay payment URL**: Create payment gateway URL
- **Redirect to payment gateway**: Send customer to payment page

### 6. Payment Processing
- **Payment successful?**: Decision point for payment result
- If failed: Display payment failure and allow retry
- If successful: Save transaction and proceed

### 7. Order Completion
- **Save payment transaction**: Store successful payment in database
- **Empty cart**: Clear customer's shopping cart
- **Display order confirmation**: Show success message to customer
- **End**: Complete the order placement process

## Key Components Involved

- **PlaceOrderController**: Main controller for order placement logic
- **PaymentController**: Handles payment processing with VNPay
- **Cart**: Manages shopping cart operations and validation
- **Order**: Represents the order entity with media items
- **Invoice**: Generated invoice for the order
- **PaymentTransaction**: Records payment details

## Error Handling

The diagram includes comprehensive error handling for:
- Product availability issues
- Delivery information validation failures
- Payment processing failures

Each error path provides appropriate user feedback and allows for correction or cancellation.