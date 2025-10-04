# Activity Diagram - Pay Order

## Sơ đồ hoạt động trực quan

```
                    CUSTOMER                           |                    AIMS SOFTWARE
                                                       |
        ● (Start)                                     |
        ↓                                             |
    [View order summary]                              |
        ↓                                             |
    ────────────────────────────────────────────────→ |
                                                       | [Display available payment methods]
                                                       |     ↓
                                                       | [Validate payment method selection]
    [Select payment method] ←────────────────────────── |     ↓
        ↓                                             |     |
    ◇ Payment method?                                 |     |
        ↓ Credit Card                                 |     |
    [Provide credit card info] ──────────────────────→ | [Validate card information]
        ↓                                             |     ↓
                                                       | ◇ Valid card info?
                                                       |     ↓ NO
                                                       | [Show error message]
    [Correct card info or choose different method] ←─── |     ↓
        ↓                                             |     ● (End)
        ● (End)                                       |     ↓ YES
                                                       | [Process credit card payment]
        ↓ COD                                         |     ↓ (merge point)
    [Confirm COD selection] ──────────────────────────→ | [Set payment status to "Pending COD"]
        ↓                                             |     ↓
                                                       | [Calculate COD fee (if any)]
        ↓ Bank Transfer                               |     ↓ (merge point)
    [Provide bank transfer details] ──────────────────→ | [Generate payment reference number]
        ↓                                             |     ↓
                                                       | [Display bank account information]
                                                       |     ↓
                                                       | [Set payment status to "Awaiting Transfer"]
                                                       |     ↓ (merge point)
                                                       | [Process payment request]
                                                       |     ↓
                                                       | ◇ Payment method = Credit Card?
                                                       |     ↓ YES
                                                       | [Connect to payment gateway]
                                                       |     ↓
                                                       | ◇ Payment gateway response?
                                                       |     ↓ SUCCESS
                                                       | [Update payment status to "Paid"]
                                                       |     ↓
                                                       | [Generate invoice]
                                                       |     ↓ (to parallel processing)
                                                       |     ↓ FAILED
                                                       | [Update payment status to "Failed"]
                                                       |     ↓
                                                       | [Show payment failure message]
    [Choose to retry or cancel] ←────────────────────── |     ↓
        ↓                                             |     |
    ◇ Retry payment?                                  |     |
        ↓ YES                                         |     |
    ────────────────────────────────────────────────→ | [Reset payment process]
                                                       |     ↓
                                                       |     ● (End)
        ↓ NO                                         |     |
    [Cancel order] ──────────────────────────────────→ | [Update order status to "Cancelled"]
        ↓                                             |     ↓
                                                       | [Release reserved inventory]
                                                       |     ↓
                                                       |     ● (End)
                                                       |     ↓ PENDING
                                                       | [Update payment status to "Processing"]
                                                       |     ↓
                                                       | [Show processing message]
                                                       |     ↓ (to parallel processing)
                                                       |     ↓ COD
                                                       | [Update payment status to "COD Confirmed"]
                                                       |     ↓
                                                       | [Generate invoice]
                                                       |     ↓ (to parallel processing)
                                                       |     ↓ Bank Transfer
                                                       | [Update payment status to "Awaiting Transfer"]
                                                       |     ↓
                                                       | [Generate payment instruction]
                                                       |     ↓
                                                       |   ╔═══════════════════════╗
                                                       |   ║     PARALLEL          ║
                                                       |   ╠═══════════════════════╣
                                                       |   ║ [Send payment         ║
                                                       |   ║  confirmation]        ║
                                                       |   ║                       ║
                                                       |   ║ [Update order         ║
                                                       |   ║  status]              ║
                                                       |   ║                       ║
                                                       |   ║ [Trigger shipping     ║
                                                       |   ║  process]             ║
                                                       |   ╚═══════════════════════╝
                                                       |     ↓
                                                       | [Display payment success message]
                                                       |     ↓
                                                       | [Redirect to order tracking]
                                                       |     ↓
                                                       |     ● (End)
```

## Mô tả các thành phần:

### Swimlanes:
- **Customer**: Các hành động của khách hàng
- **AIMS Software**: Các xử lý của hệ thống

### Các phương thức thanh toán:
1. **Credit Card**: Thanh toán bằng thẻ tín dụng trực tuyến
2. **COD (Cash on Delivery)**: Thanh toán khi nhận hàng
3. **Bank Transfer**: Chuyển khoản ngân hàng

### Các quyết định chính:
1. **Payment method?** - Lựa chọn phương thức thanh toán
2. **Valid card info?** - Kiểm tra thông tin thẻ tín dụng
3. **Payment gateway response?** - Phản hồi từ cổng thanh toán
4. **Retry payment?** - Quyết định thử lại khi thanh toán thất bại

### Xử lý song song:
Sau khi thanh toán thành công, hệ thống thực hiện 3 việc đồng thời:
- Gửi xác nhận thanh toán
- Cập nhật trạng thái đơn hàng
- Kích hoạt quy trình giao hàng

### Các trạng thái thanh toán:
- **Paid**: Đã thanh toán (Credit Card thành công)
- **Failed**: Thanh toán thất bại
- **Processing**: Đang xử lý
- **COD Confirmed**: Xác nhận COD
- **Awaiting Transfer**: Chờ chuyển khoản