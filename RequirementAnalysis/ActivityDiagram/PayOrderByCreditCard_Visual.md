# Activity Diagram - Pay Order by Credit Card

## Sơ đồ hoạt động trực quan

```
         CUSTOMER                    |            AIMS SOFTWARE              |        PAYMENT GATEWAY
                                     |                                       |         (VnPay)
     ● (Start)                      |                                       |
     ↓                              |                                       |
 [Access payment page]              |                                       |
     ↓                              |                                       |
 [Select "Credit Card"]  ──────────→|                                       |
     ↓                              | [Display credit card form]           |
                                    |     ↓                                 |
                                    | [Load secure payment interface]      |
 [Enter card number]     ←─────────|     ↓                                 |
     ↓                              |                                       |
 [Enter cardholder name]            |                                       |
     ↓                              |                                       |
 [Enter expiry date]                |                                       |
     ↓                              |                                       |
 [Enter CVV/CVC]                    |                                       |
     ↓                              |                                       |
 [Enter billing address]            |                                       |
     ↓                              |                                       |
 [Click "Pay Now"]       ──────────→|                                       |
     ↓                              | [Validate input format]               |
                                    |     ↓                                 |
                                    | ◇ All fields completed?               |
                                    |     ↓ NO                              |
                                    | [Highlight missing fields]            |
                                    |     ↓                                 |
                                    | [Show validation errors]              |
 [Complete missing info] ←─────────|     ↓                                 |
     ↓                              |     ● (End)                           |
     ● (End)                       |     ↓ YES                              |
                                    | [Perform client-side validation]      |
                                    |     ↓                                 |
                                    | ◇ Card number format valid?           |
                                    |     ↓ NO                              |
                                    | [Show "Invalid card number"]         |
 [Correct card number]   ←─────────|     ↓                                 |
     ↓                              |     ● (End)                           |
     ● (End)                       |     ↓ YES                              |
                                    | ◇ Expiry date valid?                  |
                                    |     ↓ NO                              |
                                    | [Show "Invalid expiry date"]         |
 [Correct expiry date]   ←─────────|     ↓                                 |
     ↓                              |     ● (End)                           |
     ● (End)                       |     ↓ YES                              |
                                    | ◇ CVV format valid?                   |
                                    |     ↓ NO                              |
                                    | [Show "Invalid CVV"]                 |
 [Correct CVV]           ←─────────|     ↓                                 |
     ↓                              |     ● (End)                           |
     ● (End)                       |     ↓ YES                              |
                                    | [Encrypt card information]            |
                                    |     ↓                                 |
                                    | [Prepare payment request]             |
                                    |     ↓                                 |
                                    | [Send payment request] ──────────────→| [Validate merchant credentials]
                                    |                                       |     ↓
                                    |                                       | ◇ Valid merchant?
                                    |                                       |     ↓ NO
                                    | [Log authentication error]  ←───────|     |
                                    |     ↓                                 |     ● (End)
                                    | [Show "Payment service unavailable"]|     ↓ YES
                                    |     ↓                                 | [Process card validation]
                                    |     ● (End)                          |     ↓
                                    |                                       | [Check card status with bank]
                                    |                                       |     ↓
                                    |                                       | ◇ Card valid and active?
                                    | [Receive "Invalid card"]  ←─────────|     ↓ NO
                                    |     ↓                                 |     ● (End)
                                    | [Show "Card declined"]               |     ↓ YES
 [Try different card]     ←─────────|     ↓                                 | [Check available balance]
     ↓                              |     ● (End)                          |     ↓
     ● (End)                       |                                       | ◇ Sufficient balance?
                                    | [Receive "Insufficient funds"] ←────|     ↓ NO
                                    |     ↓                                 |     ● (End)
                                    | [Show "Insufficient balance"]        |     ↓ YES
 [Try different method]   ←─────────|     ↓                                 | [Process transaction]
     ↓                              |     ● (End)                          |     ↓
     ● (End)                       |                                       | ◇ Transaction result?
                                    | [Receive success response] ←─────────|     ↓ SUCCESS
                                    |     ↓                                 | [Generate transaction ID]
                                    | [Update payment status to "Paid"]   |     ↓
                                    |     ↓                                 | [Deduct amount from account]
                                    | [Generate invoice]                    |     ↓ (to AIMS)
                                    |     ↓                                 |
                                    | [Store transaction record]           |     ↓ NETWORK ERROR
                                    |     ↓ (to parallel processing)        | (network timeout) ────────────→
                                    | [Receive network timeout] ←─────────|     |
                                    |     ↓                                 |     ● (End)
                                    | [Set payment status to "Processing"]|
                                    |     ↓                                 |     ↓ BANK DECLINE
                                    | [Show "Processing" message]          | (decline response) ────────────→
                                    |     ↓                                 |     |
                                    | [Schedule status check]              |     ● (End)
                                    |     ↓ (to parallel processing)        |
                                    | [Receive decline response] ←─────────|
                                    |     ↓                                 |
                                    | [Show "Transaction declined"]        |
 [Contact bank]           ←─────────|     ↓                                 |
     ↓                              |     ● (End)                           |
     ● (End)                       |                                       |
                                    |   ╔═══════════════════════════╗      |
                                    |   ║        PARALLEL           ║      |
                                    |   ╠═══════════════════════════╣      |
                                    |   ║ [Send payment             ║      |
                                    |   ║  confirmation email]      ║      |
                                    |   ║                           ║      |
                                    |   ║ [Update order status      ║      |
                                    |   ║  to "Paid"]               ║      |
                                    |   ║                           ║      |
                                    |   ║ [Release inventory        ║      |
                                    |   ║  reservation]             ║      |
                                    |   ║                           ║      |
                                    |   ║ [Trigger shipping         ║      |
                                    |   ║  process]                 ║      |
                                    |   ╚═══════════════════════════╝      |
                                    |     ↓                                 |
                                    | [Display payment success page]       |
                                    |     ↓                                 |
                                    | [Show transaction details]            |
                                    |     ↓                                 |
                                    | [Provide order tracking link]        |
 [View confirmation details] ←──────|     ↓                                 |
     ↓                              |                                       |
 [Save transaction receipt]         |                                       |
     ↓                              |                                       |
     ● (End)                       |                                       |
```

## Mô tả các thành phần:

### Swimlanes:
- **Customer**: Các hành động của khách hàng
- **AIMS Software**: Xử lý của hệ thống AIMS
- **Payment Gateway (VnPay)**: Xử lý của cổng thanh toán

### Các bước xác thực:
1. **Client-side validation**:
   - Kiểm tra định dạng số thẻ
   - Kiểm tra ngày hết hạn
   - Kiểm tra CVV

2. **Server-side validation**:
   - Xác thực merchant
   - Kiểm tra trạng thái thẻ
   - Kiểm tra số dư

### Các trạng thái xử lý:
- **Success**: Giao dịch thành công
- **Network Error**: Lỗi mạng, cần kiểm tra lại
- **Bank Decline**: Ngân hàng từ chối

### Xử lý lỗi:
- **Validation errors**: Hiển thị lỗi ngay trên form
- **Card errors**: Đề xuất thử thẻ khác
- **System errors**: Hiển thị thông báo lỗi hệ thống

### Xử lý song song sau thanh toán thành công:
- Gửi email xác nhận
- Cập nhật trạng thái đơn hàng
- Giải phóng reservation hàng tồn kho
- Kích hoạt quy trình giao hàng

### Bảo mật:
- Mã hóa thông tin thẻ trước khi gửi
- Sử dụng giao diện thanh toán an toàn
- Không lưu trữ thông tin thẻ nhạy cảm