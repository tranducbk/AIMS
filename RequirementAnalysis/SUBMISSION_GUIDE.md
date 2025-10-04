# Hướng Dẫn Nộp Bài Lab 03 - Activity Diagrams

## ✅ Đã Hoàn Thành

### 1. Cấu trúc thư mục
```
RequirementAnalysis/
└── ActivityDiagram/
    ├── astah/                          # Source files
    │   ├── PlaceOrder.puml
    │   ├── PayOrder.puml
    │   └── PayOrderByCreditCard.puml
    │
    ├── images/                         # Exported diagrams
    │   ├── PlaceOrder.png             (107 KB)
    │   ├── PayOrder.png               (116 KB)
    │   └── PayOrderByCreditCard.png   (165 KB)
    │
    └── README.md                       # Documentation
```

### 2. Activity Diagrams đã tạo

#### a) Place Order (PlaceOrder.png)
- **Swimlanes**: Customer, AIMS Software
- **Luồng chính**:
  - Xem giỏ hàng và tổng tiền
  - Nhập thông tin giao hàng (tên, SĐT, địa chỉ)
  - Validate thông tin
  - Tính phí vận chuyển
  - Kiểm tra tồn kho
  - Tạo đơn hàng
  - Gửi email xác nhận (parallel với hiển thị thông tin)
  
- **Decision points**: 
  - Xác nhận đơn hàng
  - Validate thông tin giao hàng
  - Chấp nhận phí ship
  - Kiểm tra tồn kho

#### b) Pay Order (PayOrder.png)
- **Swimlanes**: Customer, AIMS Software
- **Luồng chính**:
  - Xem chi tiết thanh toán
  - Chọn phương thức (Credit Card/E-Wallet/COD)
  - Xử lý thanh toán theo từng phương thức
  - Cập nhật trạng thái đơn hàng
  - Tạo hóa đơn
  - Gửi biên lai (parallel với hiển thị)

- **Decision points**:
  - Xác nhận thanh toán
  - Chọn phương thức thanh toán
  - Giao dịch thành công/thất bại

#### c) Pay Order by Credit Card (PayOrderByCreditCard.png)
- **Swimlanes**: Customer, AIMS Software, Payment Gateway
- **Luồng chính**:
  - Nhập thông tin thẻ (số thẻ, tên, expiry, CVV)
  - Validate định dạng thẻ
  - Gửi request đến VNPay Payment Gateway
  - Xác thực thẻ với ngân hàng
  - Xử lý giao dịch
  - Cập nhật đơn hàng
  - Gửi biên lai (parallel với hiển thị)

- **Decision points**:
  - Validate định dạng thẻ
  - Thẻ hợp lệ & đủ số dư
  - Xử lý lỗi (insufficient balance, invalid card)

## 📋 Các Bước Tiếp Theo

### Bước 1: Xem và kiểm tra diagrams
```bash
# Xem các file PNG trong thư mục images/
cd RequirementAnalysis/ActivityDiagram/images/
ls -lh *.png
```

### Bước 2: (Tùy chọn) Tạo file Astah (.asta)
Nếu giảng viên yêu cầu format .asta:

1. Mở Astah UML tool
2. Tạo Activity Diagram mới
3. Import hoặc vẽ lại dựa trên các file PNG có sẵn
4. Save as file .asta vào thư mục `astah/`:
   - `PlaceOrder.asta`
   - `PayOrder.asta`
   - `PayOrderByCreditCard.asta`

**Lưu ý**: File .puml (PlantUML) có thể convert sang Astah nếu cần.

### Bước 3: Tích hợp vào Use Case Specifications
Trong các file Word use case specification của bạn:

1. Thêm section "Activity Diagram" vào cuối mỗi use case
2. Insert hình PNG tương ứng
3. Đảm bảo diagram phù hợp với Main Flow và Alternative Flows đã viết

### Bước 4: Cập nhật vào SRS (Software Requirement Specification)
Khi nhóm tổng hợp SRS:

1. **Section 3 - Detailed Requirements**: 
   - Thêm use case specifications (đã có)
   - Thêm activity diagrams (vừa tạo)

2. **Section 4.2 - Usability** (phần của bạn):
   ```
   4.2 Usability
   - User interface shall be intuitive and easy to navigate
   - System shall provide clear error messages and guidance
   - Users shall be able to complete order placement within 5 minutes
   - System shall support accessibility standards (WCAG 2.1)
   - Help documentation shall be available for all major functions
   ```

3. **Section 4.3 - Reliability** (phần của bạn):
   ```
   4.3 Reliability
   - System uptime shall be at least 99.5%
   - Maximum acceptable failure rate: 1 per 1000 transactions
   - System shall recover from failures within 5 minutes
   - All transactions shall be logged for audit purposes
   - Database shall be backed up daily
   - Payment gateway integration shall have retry mechanism
   ```

### Bước 5: Submit lên GitHub
```bash
# Kiểm tra branch hiện tại
git branch

# Nếu chưa ở branch release/lab03, checkout:
# git checkout -b release/lab03

# Add files
git add RequirementAnalysis/ActivityDiagram/

# Commit (nếu được phép)
# git commit -m "Add activity diagrams for Place Order, Pay Order, and Pay Order by Credit Card"

# Push (nếu được phép)
# git push origin release/lab03
```

**⚠️ LƯU Ý**: Vì bạn đang làm background agent, GIT actions có thể được xử lý tự động. Chỉ cần đảm bảo files đã được tạo đúng chỗ.

## 📁 Checklist Nộp Bài

- [x] Tạo thư mục `RequirementAnalysis/ActivityDiagram/`
- [x] Subfolder `astah/` với source files (.puml)
- [x] Subfolder `images/` với exported diagrams (.png)
- [x] Activity diagram cho **Place Order**
- [x] Activity diagram cho **Pay Order**
- [x] Activity diagram cho **Pay Order by Credit Card**
- [ ] (Optional) Convert .puml sang .asta nếu yêu cầu
- [ ] Tích hợp diagrams vào Use Case Specifications (Word files)
- [ ] Viết phần Usability trong SRS
- [ ] Viết phần Reliability trong SRS
- [ ] Tổng hợp tất cả vào SRS chung của nhóm
- [ ] Submit lên GitHub branch `release/lab03`

## 🔍 Kiểm Tra Chất Lượng

### Diagrams phải đảm bảo:
- ✅ Có initial node (start) và end node(s) (stop)
- ✅ Swimlanes rõ ràng cho từng actor
- ✅ Decision nodes cho các điều kiện
- ✅ Fork/Join nodes cho parallel processes
- ✅ Nhất quán với use case specification
- ✅ Có xử lý alternative flows và exceptions
- ✅ Label rõ ràng cho mỗi action và decision

### Files phải có:
- ✅ Source files (để chỉnh sửa nếu cần)
- ✅ Exported images (để xem và tích hợp vào docs)
- ✅ Documentation (README)

## 📞 Liên Hệ

Nếu có thắc mắc hoặc cần điều chỉnh:
1. Kiểm tra lại use case specifications
2. So sánh diagrams với Main Flow và Alternative Flows
3. Hỏi giảng viên/TA nếu cần làm rõ requirements
4. Thảo luận với nhóm để đảm bảo consistency

---

**Chúc bạn hoàn thành lab thành công! 🎉**
