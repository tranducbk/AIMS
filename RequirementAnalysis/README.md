# Lab 03 - Software Requirement Specification (SRS)

## Tổng quan
Đây là phần công việc cá nhân cho Lab 03 của môn ITSS Software Development/Software Design and Construction tại SOICT-HUST.

## Phân công nhiệm vụ
- **Use Case Specifications**: Place Order (Customer), Pay Order, Pay Order by Credit Card
- **Activity Diagrams**: Tương ứng với 3 use case trên
- **SRS Supplementary Specification**: Reliability và Usability

## Cấu trúc thư mục

### 1. Use Case Specifications
```
RequirementAnalysis/UCSpec/
├── word/                    # File Word (.docx)
│   ├── PlaceOrder.docx
│   ├── PayOrder.docx
│   └── PayOrderByCreditCard.docx
└── pdf/                     # File PDF (export từ Word)
    ├── PlaceOrder.docx      # Cần export sang PDF
    ├── PayOrder.docx        # Cần export sang PDF
    └── PayOrderByCreditCard.docx  # Cần export sang PDF
```

### 2. Activity Diagrams
```
RequirementAnalysis/ActivityDiagram/
├── astah/                   # File Astah project (.asta)
│   ├── PlaceOrder.asta
│   ├── PayOrder.asta
│   └── PayOrderByCreditCard.asta
└── images/                  # Hình ảnh PNG
    ├── PlaceOrder.png
    ├── PayOrder.png
    ├── PayOrderByCreditCard.png
    ├── PlaceOrder.md        # Mermaid source
    ├── PayOrder.md          # Mermaid source
    └── PayOrderByCreditCard.md  # Mermaid source
```

### 3. SRS Supplementary Specification
```
RequirementAnalysis/SRS/
└── ReliabilityAndUsability.docx  # Phần 4.2 và 4.3 của SRS
```

## Hướng dẫn sử dụng

### 1. Use Case Specifications
- Các file Word đã được tạo với đầy đủ thông tin theo template chuẩn
- Cần export các file Word sang PDF và đặt vào thư mục `pdf/`
- Các file này sẽ được merge vào SRS chung của nhóm

### 2. Activity Diagrams
- **File Astah (.asta)**: Có thể mở bằng Astah UML để chỉnh sửa
- **File PNG**: Đã được tạo từ Mermaid diagram, có thể sử dụng trực tiếp
- **File Mermaid (.md)**: Source code để chỉnh sửa và tạo lại hình ảnh

### 3. SRS Supplementary Specification
- File Word chứa phần Reliability (4.3) và Usability (4.2)
- Cần merge vào SRS chung của nhóm

## Công việc cần làm tiếp

### Cá nhân:
1. Export các file Word sang PDF
2. Kiểm tra và chỉnh sửa nội dung nếu cần
3. Test các activity diagram trong Astah UML

### Nhóm:
1. Merge tất cả use case specifications vào SRS chung
2. Merge activity diagrams vào SRS
3. Merge phần Reliability và Usability vào SRS
4. Tạo file SRS hoàn chỉnh theo template
5. Submit lên GitHub repo trên branch `release/lab03`

## Lưu ý
- Tất cả file phải được submit đúng cấu trúc thư mục
- Đảm bảo tính nhất quán giữa use case spec và activity diagram
- Kiểm tra lỗi chính tả và format trước khi submit
- Deadline theo thông báo từ giảng viên/TA

## Công cụ cần thiết
- Microsoft Word (để chỉnh sửa và export PDF)
- Astah UML (để chỉnh sửa activity diagram)
- Git (để push lên GitHub)