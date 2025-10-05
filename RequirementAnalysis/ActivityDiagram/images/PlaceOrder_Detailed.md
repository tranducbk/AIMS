# Activity Diagram - Place Order (Customer) - Chi tiết

## Sơ đồ hoạt động chính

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
    
    CreateOrder --> Fork1{Fork}
    Fork1 --> UpdateStock[Update stock quantities]
    Fork1 --> GenerateInvoice[Generate invoice]
    
    UpdateStock --> Join1{Join}
    GenerateInvoice --> Join1
    Join1 --> SendConfirmation[Send order confirmation email]
    SendConfirmation --> ShowSuccess[Show order success message]
    ShowSuccess --> End3([End - Order placed successfully])
    
    classDef startEnd fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef decision fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef process fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef error fill:#ffebee,stroke:#c62828,stroke-width:2px
    classDef parallel fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    
    class Start,End1,End2,End3 startEnd
    class Login,CartEmpty,ValidateLogin,StockSufficient,ConfirmOrder decision
    class LoginPage,LoginAction,CheckCart,ValidateItems,CheckStock,CalculateTotal,ShowOrderSummary,CreateOrder,UpdateStock,GenerateInvoice,SendConfirmation,ShowSuccess process
    class LoginError,EmptyCartMsg,InsufficientStock,UpdateCart error
    class Fork1,Join1 parallel
```

## Mô tả chi tiết các thành phần

### 🎯 **Initial Node (Điểm bắt đầu)**
- **Start**: `([Customer request place order])`
- **Mô tả**: Khách hàng khởi tạo quá trình đặt hàng từ giỏ hàng

### 🔍 **Decision Nodes (Điểm quyết định)**

#### 1. **Login Check**
- **Node**: `{Is customer logged in?}`
- **Mô tả**: Kiểm tra trạng thái đăng nhập của khách hàng
- **Paths**:
  - `No` → Hiển thị trang đăng nhập
  - `Yes` → Tiếp tục kiểm tra giỏ hàng

#### 2. **Cart Empty Check**
- **Node**: `{Cart is empty?}`
- **Mô tả**: Kiểm tra xem giỏ hàng có sản phẩm không
- **Paths**:
  - `Yes` → Hiển thị thông báo giỏ hàng trống
  - `No` → Tiếp tục xác thực sản phẩm

#### 3. **Stock Sufficient Check**
- **Node**: `{Stock sufficient?}`
- **Mô tả**: Kiểm tra tồn kho cho từng sản phẩm
- **Paths**:
  - `No` → Hiển thị thông báo hết hàng
  - `Yes` → Tiếp tục tính tổng đơn hàng

#### 4. **Order Confirmation**
- **Node**: `{Customer confirms order?}`
- **Mô tả**: Khách hàng xác nhận đơn hàng
- **Paths**:
  - `No` → Hủy đơn hàng
  - `Yes` → Tạo đơn hàng

### ⚙️ **Action Nodes (Hoạt động)**

#### **Authentication Flow**
- `[Show login page]` - Hiển thị form đăng nhập
- `[Customer enters credentials]` - Khách hàng nhập thông tin
- `[Validate credentials]` - Xác thực thông tin đăng nhập

#### **Cart Management**
- `[Check shopping cart]` - Kiểm tra nội dung giỏ hàng
- `[Validate cart items]` - Xác thực các sản phẩm trong giỏ
- `[Update cart or remove items]` - Cập nhật giỏ hàng khi hết hàng

#### **Order Processing**
- `[Check stock quantity for each item]` - Kiểm tra tồn kho từng sản phẩm
- `[Calculate order total]` - Tính tổng giá trị đơn hàng
- `[Show order summary]` - Hiển thị tóm tắt đơn hàng
- `[Create order record]` - Tạo bản ghi đơn hàng

#### **Post-Order Activities**
- `[Update stock quantities]` - Cập nhật số lượng tồn kho
- `[Generate invoice]` - Tạo hóa đơn
- `[Send order confirmation email]` - Gửi email xác nhận
- `[Show order success message]` - Hiển thị thông báo thành công

### ⚡ **Parallel Processing (Xử lý song song)**

#### **Fork Node**
- **Node**: `Fork1{Fork}`
- **Mô tả**: Chia thành 2 luồng song song sau khi tạo đơn hàng
- **Parallel Activities**:
  - `[Update stock quantities]` - Cập nhật tồn kho
  - `[Generate invoice]` - Tạo hóa đơn

#### **Join Node**
- **Node**: `Join1{Join}`
- **Mô tả**: Kết hợp 2 luồng song song trước khi gửi email
- **Synchronization**: Đợi cả 2 hoạt động hoàn thành

### 🚫 **Error Handling (Xử lý lỗi)**

#### **Login Errors**
- `[Show login error]` - Hiển thị lỗi đăng nhập
- **Recovery**: Quay lại trang đăng nhập

#### **Cart Errors**
- `[Show empty cart message]` - Thông báo giỏ hàng trống
- `[Show insufficient stock message]` - Thông báo hết hàng
- **Recovery**: Cập nhật giỏ hàng hoặc kết thúc

### 🏁 **Final Nodes (Điểm kết thúc)**

1. **End1**: `([End - No order placed])` - Kết thúc không đặt hàng
2. **End2**: `([End - Order cancelled])` - Kết thúc hủy đơn hàng  
3. **End3**: `([End - Order placed successfully])` - Kết thúc đặt hàng thành công

## 🏊 **Swimlanes (Phân vùng trách nhiệm)**

### **Customer Lane**
- Customer request place order
- Customer enters credentials
- Customer confirms order

### **AIMS Software Lane**
- Tất cả các hoạt động còn lại (validation, processing, notification)

## 📊 **Performance Requirements**

- **Response Time**: < 3 giây cho mỗi bước
- **Concurrent Users**: Hỗ trợ 1000 người dùng đồng thời
- **Error Rate**: < 0.1% cho các lỗi nghiêm trọng

## 🔗 **Integration Points**

- **Database**: Lưu trữ đơn hàng, cập nhật tồn kho
- **Email Service**: Gửi email xác nhận
- **Authentication Service**: Xác thực người dùng
- **Inventory System**: Quản lý tồn kho

## 📝 **Business Rules**

1. Khách hàng phải đăng nhập để đặt hàng
2. Giỏ hàng không được trống
3. Tất cả sản phẩm phải có đủ tồn kho
4. Khách hàng phải xác nhận trước khi tạo đơn hàng
5. Quá trình đặt hàng phải atomic (thành công hoàn toàn hoặc rollback)

## 🎨 **Visual Styling**

- **Start/End Nodes**: Màu xanh dương (#e1f5fe)
- **Decision Nodes**: Màu cam (#fff3e0)
- **Process Nodes**: Màu tím (#f3e5f5)
- **Error Nodes**: Màu đỏ (#ffebee)
- **Parallel Nodes**: Màu xanh lá (#e8f5e8)