# Activity Diagram - Place Order (Customer)

## Sơ đồ hoạt động trực quan

```
                    CUSTOMER                           |                    AIMS SOFTWARE
                                                       |
        ● (Start)                                     |
        ↓                                             |
    [Select items to purchase]                        |
        ↓                                             |
    [Add items to cart]                               |
        ↓                                             |
    [Review cart items]                               |
        ↓                                             |
    [Click "Place Order"]                             |
        ↓                                             |
    ────────────────────────────────────────────────→ |
                                                       | [Validate customer info]
                                                       |     ↓
                                                       | ◇ Customer logged in?
                                                       |     ↓ NO
                                                       | [Request login/registration]
    [Provide login credentials] ←──────────────────── |     ↓
        ↓                                             |     |
    ────────────────────────────────────────────────→ | [Validate credentials]
                                                       |     ↓
                                                       | ◇ Valid credentials?
                                                       |     ↓ NO
                                                       | [Show error message]
                                                       |     ↓
                                                       |     ● (End)
                                                       |     ↓ YES
                                                       | [Authenticate customer]
                                                       |     ↓ (merge with YES from first decision)
                                                       | [Check item availability]
                                                       |     ↓
                                                       | ◇ All items available?
                                                       |     ↓ NO
                                                       | [Remove unavailable items]
                                                       |     ↓
                                                       | [Notify customer about changes]
    [Decide to continue or cancel] ←──────────────── |     ↓
        ↓                                             |     |
    ◇ Continue with available items?                  |     |
        ↓ NO                                         |     |
    ────────────────────────────────────────────────→ | [Cancel order process]
                                                       |     ↓
                                                       |     ● (End)
        ↓ YES                                         |     |
    ────────────────────────────────────────────────→ |     ↓ (merge with YES from availability check)
                                                       | [Calculate total amount]
                                                       |     ↓
                                                       | [Apply discounts (if any)]
                                                       |     ↓
                                                       | [Calculate shipping fee]
                                                       |     ↓
                                                       | [Display order summary]
    [Review order details] ←──────────────────────── |     ↓
        ↓                                             |     |
    [Confirm delivery address]                        |     |
        ↓                                             |     |
    ◇ Proceed with order?                             |     |
        ↓ NO                                         |     |
    [Cancel order] ──────────────────────────────────→ | [Clear order data]
        ↓                                             |     ↓
                                                       |     ● (End)
        ↓ YES                                         |     |
    ────────────────────────────────────────────────→ | [Generate order ID]
                                                       |     ↓
                                                       | [Create order record]
                                                       |     ↓
                                                       | [Reserve items in inventory]
                                                       |     ↓
                                                       |   ╔══════════════════════╗
                                                       |   ║     PARALLEL         ║
                                                       |   ╠══════════════════════╣
                                                       |   ║ [Send confirmation   ║
                                                       |   ║  email]              ║
                                                       |   ║                      ║
                                                       |   ║ [Update inventory]   ║
                                                       |   ║                      ║
                                                       |   ║ [Redirect to         ║
                                                       |   ║  payment]            ║
                                                       |   ╚══════════════════════╝
                                                       |     ↓
                                                       | [Display order confirmation]
                                                       |     ↓
                                                       |     ● (End)
```

## Mô tả các thành phần:

### Swimlanes:
- **Customer**: Các hành động của khách hàng
- **AIMS Software**: Các xử lý của hệ thống

### Các ký hiệu:
- `●` : Initial/Final node
- `[ ]` : Action node
- `◇` : Decision node  
- `→` : Control flow
- `╔═══╗` : Fork/Join node (parallel processing)

### Các quyết định chính:
1. **Customer logged in?** - Kiểm tra trạng thái đăng nhập
2. **Valid credentials?** - Xác thực thông tin đăng nhập
3. **All items available?** - Kiểm tra tồn kho
4. **Continue with available items?** - Quyết định của khách hàng khi có item không có sẵn
5. **Proceed with order?** - Xác nhận đơn hàng cuối cùng

### Xử lý song song:
Sau khi tạo order thành công, hệ thống thực hiện 3 việc đồng thời:
- Gửi email xác nhận
- Cập nhật kho hàng  
- Chuyển hướng đến thanh toán