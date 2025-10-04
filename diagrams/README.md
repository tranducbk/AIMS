# AIMS - Activity Diagrams

This directory contains activity diagrams for the AIMS (An Internet Media Store) project.

## Available Diagrams

### 1. Place Order (Customer) Activity Diagram
**File:** `place_order_customer_activity_diagram.puml`

This diagram illustrates the complete flow of a customer placing an order in the AIMS system.

#### Process Flow:
1. **Browse and Add to Cart**: Customer browses products and adds items to cart
2. **View Cart**: Customer reviews items in cart
3. **Check Availability**: System validates product availability
4. **Enter Delivery Info**: Customer provides delivery information (name, phone, address)
5. **Validate Information**: System validates delivery information
6. **Create Order**: System creates order from cart items
7. **Calculate Fees**: System calculates shipping fees
8. **Review & Confirm**: Customer reviews order summary and total amount
9. **Payment**: Customer enters payment information and system processes payment
10. **Confirmation**: Order is confirmed, cart is cleared, and confirmation is sent

#### Key Decision Points:
- Cart has items?
- All products available?
- Delivery info valid?
- Customer confirms order?
- Payment successful?
- Retry payment on failure?

## How to View the Diagrams

### Option 1: Using PlantUML Online Server
1. Visit [PlantUML Online](http://www.plantuml.com/plantuml/uml/)
2. Copy the contents of the `.puml` file
3. Paste into the editor
4. View the generated diagram

### Option 2: Using PlantUML CLI (if installed)
```bash
# Generate PNG
plantuml diagrams/place_order_customer_activity_diagram.puml

# Generate SVG
plantuml -tsvg diagrams/place_order_customer_activity_diagram.puml
```

### Option 3: Using VS Code Extension
1. Install the "PlantUML" extension by jebbs
2. Open the `.puml` file
3. Press `Alt+D` to preview

### Option 4: Using IntelliJ IDEA Plugin
1. Install the "PlantUML integration" plugin
2. Open the `.puml` file
3. View the rendered diagram in the preview panel

## PlantUML Syntax Reference

- `start` / `stop`: Begin and end of activity
- `:Activity;`: An activity/action
- `if (condition?) then (yes/no)`: Decision point
- `|Swimlane|`: Partition for different actors
- `note right/left`: Add explanatory notes

## Related Code Files

- `src/main/java/isd/aims/main/controller/PlaceOrderController.java`
- `src/main/java/isd/aims/main/controller/PaymentController.java`
- `src/main/java/isd/aims/main/controller/ViewCartController.java`
