# Hướng dẫn vẽ Activity Diagram trong Astah UML

## Bước 1: Tạo Project và Diagram

1. **Mở Astah UML Professional**
2. **Tạo Project mới**:
   - File → New Project
   - Đặt tên: `PlaceOrder.asta`
   - Lưu vào thư mục `RequirementAnalysis/ActivityDiagram/astah/`

3. **Tạo Activity Diagram**:
   - Right-click trên project → New Diagram → Activity Diagram
   - Đặt tên: "Place Order (Customer)"

## Bước 2: Tạo Swimlanes

1. **Thêm Swimlanes**:
   - Kéo thả "Swimlane" từ palette
   - Tạo 2 swimlanes:
     - **Customer** (trên cùng)
     - **AIMS Software** (dưới)

2. **Đặt tên Swimlanes**:
   - Double-click để edit tên
   - Customer: "Customer"
   - AIMS Software: "AIMS Software"

## Bước 3: Thêm các Node

### **Initial Node**
- Kéo thả "Initial Node" từ palette
- Đặt trong Customer lane
- Đặt tên: "Customer request place order"

### **Action Nodes** (Hình chữ nhật)
Thêm các action nodes sau vào đúng swimlane:

**Customer Lane:**
- Customer enters credentials
- Customer confirms order

**AIMS Software Lane:**
- Show login page
- Check shopping cart
- Validate cart items
- Check stock quantity
- Calculate order total
- Show order summary
- Create order record
- Update stock quantities
- Generate invoice
- Send order confirmation email
- Show order success message

### **Decision Nodes** (Hình thoi)
Thêm các decision nodes vào AIMS Software lane:
- Is customer logged in?
- Validate credentials
- Cart is empty?
- Stock sufficient?
- Customer confirms order?

### **Final Nodes** (Hình tròn với đường viền đậm)
Thêm 3 final nodes:
- End: No order placed
- End: Order cancelled
- End: Order placed successfully

## Bước 4: Thêm Control Flows

1. **Kéo thả "Control Flow" từ palette**
2. **Kết nối các node theo thứ tự**:
   ```
   Start → Login Check
   Login Check →|No| Show login page
   Login Check →|Yes| Check cart
   Show login page → Customer enters credentials
   Customer enters credentials → Validate credentials
   Validate credentials →|Invalid| Show login error
   Validate credentials →|Valid| Check cart
   Show login error → Show login page
   Check cart → Cart empty check
   Cart empty check →|Yes| Show empty cart message
   Cart empty check →|No| Validate items
   Show empty cart message → End1
   Validate items → Check stock
   Check stock → Stock sufficient check
   Stock sufficient check →|No| Show insufficient stock message
   Stock sufficient check →|Yes| Calculate total
   Show insufficient stock message → Update cart
   Update cart → Check cart
   Calculate total → Show order summary
   Show order summary → Order confirmation
   Order confirmation →|No| End2
   Order confirmation →|Yes| Create order
   Create order → Fork
   Fork → Update stock
   Fork → Generate invoice
   Update stock → Join
   Generate invoice → Join
   Join → Send confirmation
   Send confirmation → Show success
   Show success → End3
   ```

## Bước 5: Thêm Fork/Join cho Parallel Processing

1. **Thêm Fork Node**:
   - Kéo thả "Fork" từ palette
   - Đặt sau "Create order record"

2. **Thêm Join Node**:
   - Kéo thả "Join" từ palette
   - Đặt trước "Send order confirmation email"

3. **Kết nối Fork/Join**:
   - Fork → Update stock quantities
   - Fork → Generate invoice
   - Update stock quantities → Join
   - Generate invoice → Join

## Bước 6: Thêm Labels cho Control Flows

1. **Double-click trên Control Flow**
2. **Thêm labels**:
   - Yes/No cho decision nodes
   - Valid/Invalid cho validation
   - Các điều kiện khác

## Bước 7: Styling và Formatting

1. **Đặt màu sắc**:
   - Initial/Final nodes: Màu xanh dương
   - Decision nodes: Màu cam
   - Action nodes: Màu tím
   - Error nodes: Màu đỏ

2. **Layout**:
   - Sắp xếp các node theo luồng từ trên xuống dưới
   - Căn chỉnh các node trong cùng swimlane
   - Tránh đường flow chéo nhau

3. **Font và Size**:
   - Đặt font size phù hợp (12-14pt)
   - Đảm bảo text rõ ràng và dễ đọc

## Bước 8: Export Diagram

1. **Export sang Image**:
   - File → Export → Image
   - Chọn format: PNG hoặc JPG
   - Đặt độ phân giải: 300 DPI
   - Lưu vào `RequirementAnalysis/ActivityDiagram/images/PlaceOrder.png`

2. **Export sang PDF** (nếu cần):
   - File → Export → PDF
   - Lưu vào `RequirementAnalysis/ActivityDiagram/images/PlaceOrder.pdf`

## Checklist hoàn thiện

- [ ] Project đã được tạo và lưu
- [ ] Swimlanes đã được thiết lập
- [ ] Tất cả nodes đã được thêm
- [ ] Control flows đã được kết nối
- [ ] Fork/Join nodes đã được thêm
- [ ] Labels đã được thêm cho flows
- [ ] Styling đã được áp dụng
- [ ] Layout đã được tối ưu
- [ ] Diagram đã được export sang image
- [ ] File đã được lưu vào đúng thư mục

## Lưu ý quan trọng

1. **Naming Convention**: Đặt tên node ngắn gọn, rõ ràng
2. **Flow Direction**: Đảm bảo luồng đi từ trên xuống dưới
3. **Decision Labels**: Luôn có label cho các đường ra từ decision node
4. **Parallel Processing**: Sử dụng Fork/Join để thể hiện xử lý song song
5. **Error Handling**: Bao gồm tất cả các luồng lỗi và recovery
6. **Swimlanes**: Phân chia rõ ràng trách nhiệm giữa Customer và System
7. **Export Quality**: Export với độ phân giải cao để đảm bảo chất lượng

## Troubleshooting

### **Lỗi thường gặp:**
1. **Control Flow không kết nối được**: Kiểm tra xem có đang ở chế độ edit không
2. **Swimlanes không hiển thị**: Đảm bảo đã tạo Activity Diagram đúng cách
3. **Fork/Join không hoạt động**: Kiểm tra xem có kết nối đúng các node không
4. **Export bị lỗi**: Kiểm tra quyền ghi file và đường dẫn

### **Tips:**
- Sử dụng Ctrl+Z để undo
- Sử dụng Ctrl+S để save thường xuyên
- Sử dụng Zoom để xem chi tiết
- Sử dụng Grid để căn chỉnh các node