# Place Order (Customer) - Activity Diagram

## Mermaid Activity Diagram

```mermaid
graph TD
    A["Customer starts order placement"] --> B["Check cart availability"]
    B --> C{"Are all items<br/>available?"}
    C -->|No| D["Show error:<br/>Some media not available"]
    D --> E["End process"]
    C -->|Yes| F["Create Order from Cart"]
    F --> G["Calculate shipping fees"]
    G --> H["Process delivery information"]
    H --> I["Validate delivery info"]
    I --> J{"Is delivery info<br/>valid?"}
    J -->|No| K["Show validation error"]
    K --> L["End process"]
    J -->|Yes| M["Create Invoice"]
    M --> N["Calculate total amount<br/>(subtotal + VAT + shipping)"]
    N --> O["Initiate payment process"]
    O --> P["Generate VNPay payment URL"]
    P --> Q["Redirect to payment gateway"]
    Q --> R{"Payment<br/>successful?"}
    R -->|No| S["Show payment failure message"]
    S --> T["End process"]
    R -->|Yes| U["Save payment transaction"]
    U --> V["Empty cart"]
    V --> W["Show success message"]
    W --> X["End process"]

    style A fill:#e1f5fe
    style E fill:#ffebee
    style L fill:#ffebee
    style T fill:#ffebee
    style X fill:#c8e6c9
    style C fill:#fff3e0
    style J fill:#fff3e0
    style R fill:#fff3e0
```

## Flow Description

### Main Flow:
1. **Customer starts order placement** - Customer initiates the order process
2. **Check cart availability** - System validates that all items in cart are available
3. **Decision: Are all items available?**
   - If No: Show error message and end process
   - If Yes: Continue to order creation
4. **Create Order from Cart** - Convert cart items to order items
5. **Calculate shipping fees** - Determine shipping costs based on order amount
6. **Process delivery information** - Collect and process customer delivery details
7. **Validate delivery info** - Check if delivery information is valid
8. **Decision: Is delivery info valid?**
   - If No: Show validation error and end process
   - If Yes: Continue to invoice creation
9. **Create Invoice** - Generate invoice for the order
10. **Calculate total amount** - Compute final amount including VAT and shipping
11. **Initiate payment process** - Start payment workflow
12. **Generate VNPay payment URL** - Create payment gateway link
13. **Redirect to payment gateway** - Send customer to payment page
14. **Decision: Payment successful?**
    - If No: Show payment failure message and end process
    - If Yes: Continue to completion
15. **Save payment transaction** - Store successful payment in database
16. **Empty cart** - Clear customer's shopping cart
17. **Show success message** - Display order confirmation
18. **End process** - Complete the order placement

### Key Components Involved:
- **PlaceOrderController**: Manages the order placement flow
- **PaymentController**: Handles payment processing
- **Cart**: Manages shopping cart operations
- **Order**: Represents the order entity
- **Invoice**: Handles billing information
- **VNPay Subsystem**: Processes payment transactions

### Error Handling:
- Media availability validation
- Delivery information validation
- Payment failure handling
- Transaction rollback on failures