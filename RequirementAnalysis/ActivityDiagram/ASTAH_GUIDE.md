# Hướng dẫn sử dụng Activity Diagrams với Astah

## Các file đã tạo:

### 1. PlantUML Files (.puml):
- `PlaceOrder.puml` - Sơ đồ hoạt động Place Order
- `PayOrder.puml` - Sơ đồ hoạt động Pay Order  
- `PayOrderByCreditCard.puml` - Sơ đồ hoạt động Pay Order by Credit Card

### 2. Visual Documentation (.md):
- `PlaceOrder_Visual.md` - Mô tả chi tiết sơ đồ Place Order
- `PayOrder_Visual.md` - Mô tả chi tiết sơ đồ Pay Order
- `PayOrderByCreditCard_Visual.md` - Mô tả chi tiết sơ đồ Pay Order by Credit Card

## Cách import vào Astah:

### Bước 1: Tạo project mới trong Astah
1. Mở Astah Professional
2. File → New → Project
3. Chọn template phù hợp hoặc "Blank Project"

### Bước 2: Tạo Activity Diagram
1. Right-click trên project → Add → Activity Diagram
2. Đặt tên diagram (ví dụ: "PlaceOrder", "PayOrder", "PayOrderByCreditCard")

### Bước 3: Import từ PlantUML (nếu Astah hỗ trợ)
- Một số phiên bản Astah có thể import PlantUML
- Nếu không hỗ trợ, sử dụng mô tả visual để vẽ thủ công

### Bước 4: Vẽ thủ công dựa trên mô tả
Sử dụng các thành phần sau trong Astah:

#### Initial Node (●):
- Drag "Initial Node" từ palette
- Đặt ở đầu diagram

#### Activity Node (hành động):
- Drag "Activity" từ palette  
- Đặt tên theo mô tả (ví dụ: "Select items to purchase")

#### Decision Node (◇):
- Drag "Decision Node" từ palette
- Tạo các điều kiện rẽ nhánh (ví dụ: "Customer logged in?")

#### Swimlanes/Partitions:
- Drag "Partition" từ palette
- Tạo 2-3 partition: "Customer", "AIMS Software", "Payment Gateway"

#### Fork/Join Node (parallel processing):
- Drag "Fork Node" và "Join Node"
- Dùng cho xử lý song song

#### Final Node (●):
- Drag "Final Node" từ palette
- Đặt ở cuối các flow

### Bước 5: Export diagram
1. Click chuột phải vào diagram → Export
2. Chọn định dạng PNG hoặc JPG
3. Lưu vào thư mục `RequirementAnalysis/ActivityDiagram/images/`

## Cấu trúc thư mục yêu cầu:

```
RequirementAnalysis/
└── ActivityDiagram/
    ├── astah/
    │   ├── PlaceOrder.asta
    │   ├── PayOrder.asta
    │   └── PayOrderByCreditCard.asta
    └── images/
        ├── PlaceOrder.png
        ├── PayOrder.png
        └── PayOrderByCreditCard.png
```

## Lưu ý quan trọng:

1. **Đảm bảo nhất quán**: Activity diagram phải khớp với Use Case Specification bạn đã viết
2. **Swimlanes rõ ràng**: Phân chia rõ ràng các hành động của Customer và System
3. **Decision points**: Tất cả các điều kiện phải có đường đi YES/NO
4. **Parallel processing**: Sử dụng Fork/Join cho các tác vụ đồng thời
5. **Error handling**: Bao gồm các trường hợp lỗi và exception

## Checklist trước khi nộp:

- [ ] Đã tạo 3 file .asta trong thư mục astah/
- [ ] Đã export 3 file image trong thư mục images/  
- [ ] Tất cả diagram đều có Initial và Final nodes
- [ ] Swimlanes được đặt tên chính xác
- [ ] Tất cả decision nodes đều có điều kiện rõ ràng
- [ ] Các parallel processes được biểu diễn đúng
- [ ] Diagram nhất quán với Use Case Specification