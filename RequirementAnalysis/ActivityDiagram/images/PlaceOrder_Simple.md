# Activity Diagram - Place Order (Customer) - Phiên bản đơn giản

## Sơ đồ hoạt động cơ bản

```mermaid
graph TD
    A([Start: Customer request place order]) --> B{Is customer logged in?}
    B -->|No| C[Show login page]
    C --> D[Customer enters credentials]
    D --> E{Validate credentials}
    E -->|Invalid| F[Show login error]
    F --> C
    E -->|Valid| G[Check shopping cart]
    B -->|Yes| G
    
    G --> H{Cart is empty?}
    H -->|Yes| I[Show empty cart message]
    I --> J([End: No order placed])
    H -->|No| K[Validate cart items]
    
    K --> L[Check stock quantity]
    L --> M{Stock sufficient?}
    M -->|No| N[Show insufficient stock message]
    N --> O[Update cart or remove items]
    O --> G
    M -->|Yes| P[Calculate order total]
    
    P --> Q[Show order summary]
    Q --> R{Customer confirms order?}
    R -->|No| S([End: Order cancelled])
    R -->|Yes| T[Create order record]
    
    T --> U[Update stock quantities]
    T --> V[Generate invoice]
    U --> W[Send order confirmation email]
    V --> W
    W --> X[Show order success message]
    X --> Y([End: Order placed successfully])
```

## Hướng dẫn chuyển đổi sang Astah UML

### 1. **Tạo Project mới trong Astah**
- Mở Astah UML Professional
- Tạo project mới: `PlaceOrder.asta`
- Chọn Activity Diagram

### 2. **Tạo Swimlanes**
- **Customer Lane**: Chứa các hoạt động của khách hàng
- **AIMS Software Lane**: Chứa các hoạt động của hệ thống

### 3. **Thêm các Node**

#### **Initial Node**
- Kéo thả Initial Node từ palette
- Đặt tên: "Customer request place order"
- Đặt trong Customer Lane

#### **Action Nodes** (Hình chữ nhật)
- Show login page
- Customer enters credentials
- Check shopping cart
- Validate cart items
- Check stock quantity
- Calculate order total
- Show order summary
- Create order record
- Update stock quantities
- Generate invoice
- Send order confirmation email
- Show order success message

#### **Decision Nodes** (Hình thoi)
- Is customer logged in?
- Validate credentials
- Cart is empty?
- Stock sufficient?
- Customer confirms order?

#### **Final Nodes** (Hình tròn với đường viền đậm)
- End: No order placed
- End: Order cancelled
- End: Order placed successfully

### 4. **Thêm Control Flows**
- Kéo thả Control Flow từ palette
- Kết nối các node theo sơ đồ Mermaid
- Thêm labels cho các điều kiện (Yes/No, Valid/Invalid)

### 5. **Thêm Fork/Join cho Parallel Processing**
- Sau "Create order record", thêm Fork Node
- Tạo 2 luồng song song:
  - Update stock quantities
  - Generate invoice
- Thêm Join Node trước "Send order confirmation email"

### 6. **Styling và Formatting**
- Đặt màu sắc khác nhau cho các loại node
- Thêm notes cho các business rules
- Kiểm tra layout và alignment

## Checklist hoàn thiện

- [ ] Tất cả các node đã được tạo
- [ ] Control flows đã được kết nối đúng
- [ ] Swimlanes đã được phân chia rõ ràng
- [ ] Fork/Join nodes cho parallel processing
- [ ] Decision labels (Yes/No, Valid/Invalid)
- [ ] Final nodes cho tất cả kết thúc
- [ ] Layout đẹp và dễ đọc
- [ ] Export sang PNG/JPG với độ phân giải cao

## Lưu ý quan trọng

1. **Naming Convention**: Đặt tên node ngắn gọn, rõ ràng
2. **Flow Direction**: Đảm bảo luồng đi từ trên xuống dưới, trái sang phải
3. **Decision Labels**: Luôn có label cho các đường ra từ decision node
4. **Parallel Processing**: Sử dụng Fork/Join để thể hiện xử lý song song
5. **Error Handling**: Bao gồm tất cả các luồng lỗi và recovery
6. **Swimlanes**: Phân chia rõ ràng trách nhiệm giữa Customer và System

## File cần tạo

- `PlaceOrder.asta` - File Astah project
- `PlaceOrder.png` - Hình ảnh export (300 DPI)
- `PlaceOrder.jpg` - Hình ảnh export (nếu cần)