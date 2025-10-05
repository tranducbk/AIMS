# Hướng dẫn nộp bài Lab 03 - Activity Diagrams và SRS

## Cấu trúc thư mục đã tạo

```
RequirementAnalysis/
├── UCSpec/
│   ├── word/          # Đặt file Word (.docx) cho từng use case
│   └── pdf/           # Export các file Word sang PDF
├── ActivityDiagram/
│   ├── astah/         # File Astah project (.asta) - CẦN TẠO
│   └── images/        # Export diagram sang PNG/JPG - CẦN TẠO
└── SRS/
    └── Reliability_and_Usability.md  # Phần Reliability và Usability
```

## Các file đã hoàn thành

### 1. Activity Diagrams (Mermaid format)
- ✅ `ActivityDiagram/images/PlaceOrder.md` - Activity Diagram cho Place Order
- ✅ `ActivityDiagram/images/PayOrder.md` - Activity Diagram cho Pay Order  
- ✅ `ActivityDiagram/images/PayOrderByCreditCard.md` - Activity Diagram cho Pay Order by Credit Card

### 2. SRS Content
- ✅ `SRS/Reliability_and_Usability.md` - Phần Reliability và Usability

## Các bước cần làm để hoàn thiện

### Bước 1: Chuyển đổi Mermaid sang Astah UML
1. Mở Astah UML Professional
2. Tạo project mới cho từng use case:
   - `PlaceOrder.asta`
   - `PayOrder.asta` 
   - `PayOrderByCreditCard.asta`
3. Vẽ lại các activity diagram theo Mermaid đã cung cấp
4. Lưu vào thư mục `ActivityDiagram/astah/`

### Bước 2: Export hình ảnh từ Astah
1. Trong Astah, chọn Export > Image
2. Chọn format PNG hoặc JPG
3. Export với độ phân giải cao (300 DPI)
4. Lưu vào thư mục `ActivityDiagram/images/`:
   - `PlaceOrder.png`
   - `PayOrder.png`
   - `PayOrderByCreditCard.png`

### Bước 3: Tạo file Word cho Use Case Specifications
Tạo các file Word trong `UCSpec/word/`:
- `PlaceOrder.docx`
- `PayOrder.docx`
- `PayOrderByCreditCard.docx`

### Bước 4: Export Word sang PDF
Export các file Word sang PDF và đặt vào `UCSpec/pdf/`:
- `PlaceOrder.pdf`
- `PayOrder.pdf`
- `PayOrderByCreditCard.pdf`

### Bước 5: Tạo SRS Document
Tạo file Word chính cho SRS:
- `TEAM-XXSoftwareRequirementSpecification-Ver1.0.docx`
- Export sang PDF: `TEAM-XXSoftwareRequirementSpecification-Ver1.0.pdf`

## Hướng dẫn sử dụng Mermaid Diagrams

### Cách xem các diagram:
1. Mở file `.md` trong editor hỗ trợ Mermaid (VS Code với Mermaid extension)
2. Hoặc sử dụng Mermaid Live Editor: https://mermaid.live/
3. Copy code Mermaid và paste vào editor để xem hình ảnh

### Cách chuyển đổi sang Astah:
1. Đọc kỹ các node và flow trong Mermaid
2. Tạo tương ứng trong Astah:
   - `([text])` → Initial/Final Node
   - `[text]` → Action Node  
   - `{text}` → Decision Node
   - `|text|` → Fork/Join Node

## Checklist nộp bài

### Activity Diagrams
- [ ] PlaceOrder.asta (Astah project)
- [ ] PayOrder.asta (Astah project)
- [ ] PayOrderByCreditCard.asta (Astah project)
- [ ] PlaceOrder.png (exported image)
- [ ] PayOrder.png (exported image)
- [ ] PayOrderByCreditCard.png (exported image)

### Use Case Specifications
- [ ] PlaceOrder.docx (Word document)
- [ ] PayOrder.docx (Word document)
- [ ] PayOrderByCreditCard.docx (Word document)
- [ ] PlaceOrder.pdf (PDF export)
- [ ] PayOrder.pdf (PDF export)
- [ ] PayOrderByCreditCard.pdf (PDF export)

### SRS Document
- [ ] TEAM-XXSoftwareRequirementSpecification-Ver1.0.docx
- [ ] TEAM-XXSoftwareRequirementSpecification-Ver1.0.pdf
- [ ] Reliability và Usability sections đã được thêm vào SRS

## Lưu ý quan trọng

1. **Branch**: Push tất cả lên branch `release/lab03`
2. **File size**: Nếu file lớn, sử dụng Git LFS
3. **Naming convention**: Đặt tên file theo đúng quy ước
4. **Team coordination**: Phối hợp với nhóm để merge các phần khác vào SRS
5. **Version control**: Cập nhật version number khi có thay đổi

## Tools cần thiết

- **Astah UML Professional**: Để vẽ activity diagrams
- **Microsoft Word**: Để tạo use case specifications và SRS
- **Mermaid Live Editor**: Để preview Mermaid diagrams
- **Git**: Để push lên repository

## Support

Nếu cần hỗ trợ:
1. Kiểm tra lại PDF lab để đảm bảo đúng format
2. Tham khảo ví dụ "Place Order" trong PDF
3. Liên hệ TA hoặc giảng viên nếu có thắc mắc về template