# LAB 03 - ACTIVITY DIAGRAMS - SUBMISSION CHECKLIST

## ✅ Đã hoàn thành:

### 1. Cấu trúc thư mục theo yêu cầu:
```
RequirementAnalysis/
└── ActivityDiagram/
    ├── astah/
    │   ├── ASTAH_TEMPLATE.md (hướng dẫn tạo file .asta)
    │   └── (Cần tạo: PlaceOrder.asta, PayOrder.asta, PayOrderByCreditCard.asta)
    ├── images/
    │   ├── README.md (hướng dẫn export ảnh)
    │   └── (Cần export: PlaceOrder.png, PayOrder.png, PayOrderByCreditCard.png)
    ├── PlaceOrder.puml (PlantUML source)
    ├── PlaceOrder_Visual.md (Sơ đồ ASCII + mô tả)
    ├── PayOrder.puml (PlantUML source)
    ├── PayOrder_Visual.md (Sơ đồ ASCII + mô tả)
    ├── PayOrderByCreditCard.puml (PlantUML source)
    ├── PayOrderByCreditCard_Visual.md (Sơ đồ ASCII + mô tả)
    └── ASTAH_GUIDE.md (Hướng dẫn chi tiết)
```

### 2. Activity Diagrams đã tạo:

#### 📋 Place Order (Customer)
- **Swimlanes**: Customer, AIMS Software
- **Key flows**: Login validation, item availability check, order confirmation
- **Decision points**: Login status, credentials validity, item availability, order confirmation
- **Parallel processing**: Send email, update inventory, redirect to payment
- **File**: `PlaceOrder.puml`, `PlaceOrder_Visual.md`

#### 💳 Pay Order  
- **Swimlanes**: Customer, AIMS Software
- **Key flows**: Payment method selection, processing different payment types
- **Decision points**: Payment method, card validation, gateway response, retry logic
- **Payment methods**: Credit Card, COD, Bank Transfer
- **Parallel processing**: Send confirmation, update order, trigger shipping
- **File**: `PayOrder.puml`, `PayOrder_Visual.md`

#### 🔒 Pay Order by Credit Card
- **Swimlanes**: Customer, AIMS Software, Payment Gateway (VnPay)
- **Key flows**: Card input validation, secure payment processing, transaction handling
- **Decision points**: Field validation, card format checks, gateway responses
- **Error handling**: Invalid card, insufficient funds, network errors
- **Parallel processing**: Confirmation email, order update, inventory release, shipping trigger  
- **File**: `PayOrderByCreditCard.puml`, `PayOrderByCreditCard_Visual.md`

## 📝 Việc cần làm tiếp theo:

### Bước 1: Tạo file Astah (.asta)
1. Mở Astah Professional
2. Tạo 3 project riêng biệt cho mỗi use case
3. Sử dụng file `ASTAH_TEMPLATE.md` làm hướng dẫn
4. Vẽ activity diagram dựa trên PlantUML và Visual diagram đã tạo
5. Lưu thành file `.asta` trong thư mục `astah/`

### Bước 2: Export ảnh (.png)  
1. Từ mỗi diagram trong Astah, export thành PNG
2. Đặt tên theo quy ước: `PlaceOrder.png`, `PayOrder.png`, `PayOrderByCreditCard.png`
3. Lưu vào thư mục `images/`

### Bước 3: Kiểm tra chất lượng
- [ ] Activity diagram nhất quán với Use Case Specification đã viết
- [ ] Tất cả swimlanes được đặt tên đúng
- [ ] Các decision nodes có điều kiện rõ ràng  
- [ ] Fork/Join nodes được sử dụng đúng cho parallel processing
- [ ] Tất cả flows đều có Initial và Final nodes
- [ ] Error cases được xử lý đầy đủ

### Bước 4: Commit lên GitHub
```bash
git add RequirementAnalysis/ActivityDiagram/
git commit -m "Add activity diagrams for Place Order, Pay Order, and Pay Order by Credit Card use cases"  
git push origin release/lab03
```

## 🎯 Điểm mạnh của các diagram đã tạo:

1. **Hoàn chỉnh**: Bao phủ tất cả main flows và alternative flows
2. **Chi tiết**: Xử lý cả success cases và error cases
3. **Thực tế**: Dựa trên kiến trúc hệ thống AIMS thực tế
4. **Nhất quán**: Sync với use case specifications
5. **Chuẩn UML**: Tuân thủ đúng ký hiệu Activity Diagram

## 📚 Tài liệu tham khảo:
- `ASTAH_GUIDE.md`: Hướng dẫn chi tiết sử dụng Astah
- `*_Visual.md`: Sơ đồ ASCII và mô tả từng diagram
- `*.puml`: Source code PlantUML để tham khảo

## ⚠️ Lưu ý quan trọng:
- Đảm bảo file .asta và .png có cùng nội dung
- Kiểm tra lại spelling và grammar trong diagram
- Confirm với team về consistency với phần Use Case Specification
- Test diagram với stakeholders nếu có thể

---
**Status**: ✅ Sẵn sàng để tạo file Astah và export ảnh  
**Next**: Sử dụng Astah để tạo file .asta và export .png theo hướng dẫn