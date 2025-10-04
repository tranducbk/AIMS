# Activity Diagrams - Lab 03

Thư mục này chứa activity diagrams cho các use case được phân công.

## Cấu trúc thư mục

```
ActivityDiagram/
├── astah/                  # Source files (PlantUML format)
│   ├── PlaceOrder.puml
│   ├── PayOrder.puml
│   └── PayOrderByCreditCard.puml
│
└── images/                 # Exported diagrams (PNG format)
    ├── PlaceOrder.png
    ├── PayOrder.png
    └── PayOrderByCreditCard.png
```

## Các Use Case

### 1. Place Order (Customer)
**File**: `PlaceOrder.puml` / `PlaceOrder.png`

**Mô tả**: Activity diagram cho use case đặt hàng của khách hàng, bao gồm:
- Xem lại giỏ hàng và tổng tiền
- Nhập thông tin giao hàng (tên, SĐT, địa chỉ)
- Xác nhận phí vận chuyển
- Kiểm tra tồn kho
- Tạo đơn hàng và gửi xác nhận

**Swimlanes**: 
- Customer (Khách hàng)
- AIMS Software (Hệ thống)

**Các decision points chính**:
- Confirm order? (Xác nhận đơn hàng?)
- Validate delivery info? (Thông tin giao hàng hợp lệ?)
- Accept shipping? (Chấp nhận phí ship?)
- All items available? (Đủ hàng trong kho?)

### 2. Pay Order
**File**: `PayOrder.puml` / `PayOrder.png`

**Mô tả**: Activity diagram cho use case thanh toán đơn hàng, bao gồm:
- Xem chi tiết thanh toán
- Chọn phương thức thanh toán (Credit Card, E-Wallet, COD)
- Xử lý thanh toán theo từng phương thức
- Cập nhật trạng thái đơn hàng và tạo hóa đơn

**Swimlanes**:
- Customer (Khách hàng)
- AIMS Software (Hệ thống)

**Các decision points chính**:
- Confirm payment? (Xác nhận thanh toán?)
- Payment method selected? (Phương thức thanh toán được chọn?)
- Transaction successful? (Giao dịch thành công?)

### 3. Pay Order by Credit Card
**File**: `PayOrderByCreditCard.puml` / `PayOrderByCreditCard.png`

**Mô tả**: Activity diagram cho use case thanh toán qua thẻ tín dụng (extension của Pay Order), bao gồm:
- Nhập thông tin thẻ (số thẻ, tên chủ thẻ, ngày hết hạn, CVV)
- Validate định dạng thẻ
- Gửi request đến Payment Gateway (VNPay)
- Xử lý kết quả giao dịch (thành công/thất bại)
- Cập nhật đơn hàng và gửi biên lai

**Swimlanes**:
- Customer (Khách hàng)
- AIMS Software (Hệ thống)
- Payment Gateway (Cổng thanh toán - VNPay)

**Các decision points chính**:
- Card format valid? (Định dạng thẻ hợp lệ?)
- Card valid and sufficient balance? (Thẻ hợp lệ và đủ số dư?)

## Lưu ý về diagrams

1. **Định dạng source**: Các file .puml sử dụng PlantUML format, có thể:
   - Mở bằng text editor
   - Render lại bằng PlantUML tool
   - Import vào Astah (nếu cần)

2. **Swimlanes/Partitions**: Mỗi diagram có các swimlanes rõ ràng để phân biệt actors và system components

3. **Fork/Join nodes**: Được sử dụng cho các hoạt động song song (ví dụ: gửi email và hiển thị thông báo)

4. **Decision nodes**: Thể hiện các điểm quyết định trong flow (diamond shape)

5. **Initial và Final nodes**: 
   - Mỗi diagram có 1 initial node (start)
   - Có thể có nhiều final nodes (stop) tùy theo outcomes

## Cách sử dụng

### Xem diagrams
Mở các file PNG trong thư mục `images/` để xem visual diagrams.

### Chỉnh sửa diagrams
1. Mở file .puml trong thư mục `astah/`
2. Chỉnh sửa theo cú pháp PlantUML
3. Render lại bằng lệnh:
```bash
java -jar plantuml.jar -tpng astah/*.puml -o images/
```

### Import vào Astah
Nếu cần tạo file .asta:
1. Mở Astah UML
2. Import hoặc vẽ lại dựa trên diagrams có sẵn
3. Save as .asta format
4. Đặt vào thư mục `astah/`

## Tham khảo
- PlantUML Activity Diagram: https://plantuml.com/activity-diagram-beta
- Astah Activity Diagram Guide: https://astah.net/support/astah-pro/user-guide/activity-diagram/
