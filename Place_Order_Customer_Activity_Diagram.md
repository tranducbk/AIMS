# Sơ đồ Hoạt động: Đặt hàng (Khách hàng) - Place Order (Customer)

## Mô tả
Sơ đồ hoạt động này mô tả quy trình đặt hàng của khách hàng trong hệ thống AIMS.

## Sơ đồ hoạt động UML

```
┌─────────────────────────────────────────────────────────────────────┐
│                   PLACE ORDER (CUSTOMER) ACTIVITY DIAGRAM          │
└─────────────────────────────────────────────────────────────────────┘

    ●  [Start]
    │
    ▼
┌──────────────────────┐
│   Browse Products    │ ← Customer views available media/products
└──────────────────────┘
    │
    ▼
┌──────────────────────┐
│   Add to Cart       │ ← Customer adds items to cart
└──────────────────────┘
    │
    ▼
┌──────────────────────┐
│   Review Cart       │ ← Customer reviews cart contents
└──────────────────────┘
    │
    ▼
┌──────────────────────┐
│   Click Place Order │ ← Customer initiates order placement
└──────────────────────┘
    │
    ▼
◇──────────────────────◇
│ Check Product        │ ← System checks product availability
│ Availability         │   (Cart.checkAvailabilityOfProduct())
◇──────────────────────◇
    │               │
    │ Available     │ Not Available
    ▼               ▼
┌──────────────────────┐   ┌──────────────────────┐
│   Create Order      │   │   Show Error         │
│   from Cart         │   │   Message            │
└──────────────────────┘   └──────────────────────┘
    │                           │
    ▼                           ▼
┌──────────────────────┐       ●  [End - Failure]
│   Create Invoice    │
└──────────────────────┘
    │
    ▼
┌──────────────────────┐
│   Enter Delivery    │ ← Customer provides shipping information
│   Information       │   (name, address, phone)
└──────────────────────┘
    │
    ▼
◇──────────────────────◇
│ Validate Delivery    │ ← System validates delivery info
│ Information          │   (validateDeliveryInfo())
◇──────────────────────◇
    │               │
    │ Valid         │ Invalid
    ▼               ▼
┌──────────────────────┐   ┌──────────────────────┐
│   Calculate         │   │   Show Validation    │
│   Shipping Fee      │   │   Error              │
└──────────────────────┘   └──────────────────────┘
    │                           │
    ▼                           │
┌──────────────────────┐       │
│   Calculate Total   │       │
│   Amount (VAT +     │       │
│   Shipping)         │       │
└──────────────────────┘       │
    │                           │
    ▼                           │
┌──────────────────────┐       │
│   Show Order        │       │
│   Summary           │       │
└──────────────────────┘       │
    │                           │
    ▼                           │
◇──────────────────────◇       │
│ Customer Confirms    │       │
│ Order?               │       │
◇──────────────────────◇       │
    │               │           │
    │ Confirm       │ Cancel    │
    ▼               ▼           │
┌──────────────────────┐   ┌──────────────────────┐
│   Proceed to        │   │   Return to Cart     │
│   Payment           │   └──────────────────────┘
└──────────────────────┘       │
    │                           │
    ▼                           │
┌──────────────────────┐       │
│   Process Payment   │       │
│   (VNPay)           │       │
└──────────────────────┘       │
    │                           │
    ▼                           │
◇──────────────────────◇       │
│ Payment Successful?  │       │
◇──────────────────────◇       │
    │               │           │
    │ Success       │ Failed    │
    ▼               ▼           │
┌──────────────────────┐   ┌──────────────────────┐
│   Save Transaction  │   │   Show Payment       │
│   to Database       │   │   Error              │
└──────────────────────┘   └──────────────────────┘
    │                           │
    ▼                           │
┌──────────────────────┐       │
│   Empty Cart        │       │
└──────────────────────┘       │
    │                           │
    ▼                           │
┌──────────────────────┐       │
│   Show Order        │       │
│   Confirmation      │       │
└──────────────────────┘       │
    │                           │
    ▼                           │
    ●  [End - Success]          │
                                │
                                ▼
                                ●  [End - Return to Cart/Retry]
```

## Chi tiết các bước

### 1. Giai đoạn Chuẩn bị
- **Browse Products**: Khách hàng duyệt xem các sản phẩm có sẵn
- **Add to Cart**: Thêm sản phẩm vào giỏ hàng
- **Review Cart**: Xem lại giỏ hàng

### 2. Giai đoạn Khởi tạo Đơn hàng
- **Click Place Order**: Bắt đầu quy trình đặt hàng
- **Check Product Availability**: Kiểm tra tính khả dụng của sản phẩm
  - Gọi `Cart.checkAvailabilityOfProduct()`
  - Ném `MediaNotAvailableException` nếu không đủ hàng

### 3. Giai đoạn Tạo Đơn hàng
- **Create Order**: Tạo đơn hàng từ giỏ hàng
  - Chuyển đổi `CartMedia` thành `OrderMedia`
- **Create Invoice**: Tạo hóa đơn từ đơn hàng

### 4. Giai đoạn Thông tin Giao hàng
- **Enter Delivery Information**: Nhập thông tin giao hàng
  - Tên người nhận
  - Địa chỉ giao hàng
  - Số điện thoại
- **Validate Delivery Information**: Xác thực thông tin
  - `validateName()`, `validateAddress()`, `validatePhoneNumber()`

### 5. Giai đoạn Tính toán Chi phí
- **Calculate Shipping Fee**: Tính phí vận chuyển
  - Sử dụng thuật toán ngẫu nhiên (0-10% của tổng đơn hàng)
- **Calculate Total Amount**: Tính tổng tiền
  - Bao gồm VAT và phí vận chuyển

### 6. Giai đoạn Xác nhận và Thanh toán
- **Show Order Summary**: Hiển thị tóm tắt đơn hàng
- **Customer Confirms Order**: Khách hàng xác nhận
- **Process Payment**: Xử lý thanh toán qua VNPay
- **Payment Result**: Xử lý kết quả thanh toán

### 7. Giai đoạn Hoàn tất
- **Save Transaction**: Lưu giao dịch vào database (nếu thành công)
- **Empty Cart**: Làm trống giỏ hàng
- **Show Confirmation**: Hiển thị xác nhận đơn hàng

## Các Actor
- **Customer (Khách hàng)**: Người thực hiện đặt hàng
- **System (Hệ thống)**: Xử lý logic nghiệp vụ và lưu trữ

## Các Exception Cases
- `MediaNotAvailableException`: Sản phẩm không có sẵn
- `InvalidDeliveryInfoException`: Thông tin giao hàng không hợp lệ
- `PaymentException`: Lỗi trong quá trình thanh toán
- `PlaceOrderException`: Lỗi chung trong đặt hàng

## Hệ thống con liên quan
- **Cart Management**: Quản lý giỏ hàng
- **Order Processing**: Xử lý đơn hàng
- **Payment System**: Hệ thống thanh toán VNPay
- **Inventory Management**: Quản lý kho hàng