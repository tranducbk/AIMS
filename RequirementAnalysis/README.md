# Lab 03 - Activity Diagrams và Software Requirement Specification

## Tổng quan
Đây là phần công việc cá nhân cho Lab 03 môn ITSS Software Development/Software Design and Construction tại SOICT-HUST.

## Phân công nhiệm vụ
- **Use Cases**: Place Order (Customer), Pay Order, Pay Order by Credit Card
- **SRS Sections**: Reliability & Usability

## Cấu trúc thư mục

```
RequirementAnalysis/
├── UCSpec/                    # Use Case Specifications
│   ├── word/                  # File Word (.docx)
│   └── pdf/                   # File PDF export
├── ActivityDiagram/           # Activity Diagrams
│   ├── astah/                 # File Astah project (.asta)
│   └── images/                # Hình ảnh export (.png/.jpg)
├── SRS/                       # Software Requirement Specification
│   └── Reliability_and_Usability.md
├── SUBMISSION_GUIDE.md        # Hướng dẫn nộp bài
└── README.md                  # File này
```

## Các file đã hoàn thành

### Activity Diagrams (Mermaid format)
1. **Place Order (Customer)** - `ActivityDiagram/images/PlaceOrder.md`
   - Bao gồm: Login check, cart validation, stock check, order creation
   - Swimlanes: Customer, AIMS Software
   - Decision points: Login status, cart empty, stock sufficient, order confirmation

2. **Pay Order** - `ActivityDiagram/images/PayOrder.md`
   - Bao gồm: Payment method selection, validation, processing
   - Swimlanes: Customer, AIMS Software, Bank System, Warehouse
   - Payment methods: Credit Card, Bank Transfer, COD

3. **Pay Order by Credit Card** - `ActivityDiagram/images/PayOrderByCreditCard.md`
   - Bao gồm: Card validation, bank processing, error handling
   - Swimlanes: Customer, AIMS Software, Bank System
   - Validation steps: Format, expiry, CVV, cardholder, balance

### SRS Content
- **Reliability & Usability** - `SRS/Reliability_and_Usability.md`
  - Usability: UI consistency, learning curve, accessibility, error handling
  - Reliability: System availability, data integrity, error rates, recovery
  - Performance: Response times, throughput, resource utilization

## Các bước tiếp theo

1. **Chuyển đổi sang Astah UML**: Sử dụng Mermaid diagrams làm reference để vẽ trong Astah
2. **Tạo Use Case Specifications**: Viết chi tiết các use case trong Word
3. **Tổng hợp SRS**: Merge với các phần khác của nhóm
4. **Export và nộp bài**: Theo hướng dẫn trong SUBMISSION_GUIDE.md

## Tools cần thiết
- Astah UML Professional
- Microsoft Word
- Mermaid Live Editor (để preview diagrams)

## Liên hệ
Nếu có thắc mắc về phần công việc này, vui lòng liên hệ qua MSTeams hoặc email.