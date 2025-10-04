# Template Astah Project Structure

## Để tạo file .asta trong Astah:

### 1. PlaceOrder.asta
- **Project Name**: PlaceOrder
- **Diagram Name**: Place Order Activity Diagram
- **Actors/Swimlanes**: Customer, AIMS Software
- **Key Elements**:
  - Initial Node: "Customer request to place order"
  - Decision Nodes: "Customer logged in?", "Valid credentials?", "All items available?", "Continue with available items?", "Proceed with order?"
  - Fork Node: After order creation (parallel: send email, update inventory, redirect to payment)
  - Final Node: "Order confirmed"

### 2. PayOrder.asta  
- **Project Name**: PayOrder
- **Diagram Name**: Pay Order Activity Diagram
- **Actors/Swimlanes**: Customer, AIMS Software
- **Key Elements**:
  - Initial Node: "Customer selects payment"
  - Decision Nodes: "Payment method?", "Valid card info?", "Payment gateway response?", "Retry payment?"
  - Multiple paths: Credit Card, COD, Bank Transfer
  - Fork Node: After successful payment (parallel: send confirmation, update order, trigger shipping)
  - Final Node: "Payment completed"

### 3. PayOrderByCreditCard.asta
- **Project Name**: PayOrderByCreditCard  
- **Diagram Name**: Pay Order by Credit Card Activity Diagram
- **Actors/Swimlanes**: Customer, AIMS Software, Payment Gateway (VnPay)
- **Key Elements**:
  - Initial Node: "Access payment page"
  - Multiple Decision Nodes: Field validation, card validation, transaction processing
  - Three-way interaction between Customer, AIMS, and Payment Gateway
  - Fork Node: After successful transaction (parallel: email, order update, inventory, shipping)
  - Final Node: "Transaction completed"

## Naming Convention trong Astah:

### Activity Names:
- Use descriptive action verbs
- Examples: "Validate customer info", "Process payment", "Send confirmation email"

### Decision Guard Conditions:
- Use clear yes/no questions
- Examples: "[Customer logged in?] yes/no", "[Card valid?] yes/no"

### Swimlane Names:
- Customer
- AIMS Software  
- Payment Gateway (VnPay)

## Export Settings:
- **Format**: PNG (recommended) or JPG
- **Resolution**: High (300 DPI minimum)
- **Size**: Fit to page
- **Background**: White

## File Naming:
- Astah files: `UseCaseName.asta`
- Image files: `UseCaseName.png`
- Keep consistent naming across all files