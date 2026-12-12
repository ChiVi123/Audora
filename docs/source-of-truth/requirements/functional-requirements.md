---
document_id: AUDORA-FR
title: Functional Requirements
version: 0.4.0
status: approved
phase: 2.2.1
last_updated: 2026-12-12
---

# AUDORA — Functional Requirements

## 1. Actors & Roles

| Role / Actor | Description |
|---|---|
| Guest | Người truy cập chưa đăng nhập. |
| Customer | Người dùng đã đăng ký và đăng nhập. |
| Admin | Người quản trị hệ thống; MVP chỉ có một Admin role. |
| VNPay Sandbox | Hệ thống bên ngoài xử lý giao dịch thanh toán thử nghiệm. |
| AUDORA System | Hệ thống thực hiện các chức năng nghiệp vụ và tự động hóa. |

## 2. Functional Requirements

### 2.1 Guest
- Browse Products: Xem danh sách sản phẩm và danh mục.
- Search & Filter Products: Tìm kiếm và lọc sản phẩm.
- View Product Details: Xem thông tin và thông số sản phẩm.
- Compare Products: So sánh tối đa 5 sản phẩm.
- Manage Guest Cart: Quản lý giỏ hàng trong phiên truy cập.
- Register & Sign In: Đăng ký hoặc đăng nhập tài khoản.

### 2.2 Customer
- Manage Profile: Xem và cập nhật thông tin cá nhân.
- Manage Cart: Quản lý giỏ hàng gắn với tài khoản.
- Checkout: Tạo đơn hàng từ giỏ hàng.
- Make Payment: Thanh toán đơn hàng qua VNPay Sandbox.
- View Order History: Xem lịch sử mua hàng.
- Track Orders: Theo dõi trạng thái đơn hàng.
- Confirm Receipt: Xác nhận đã nhận hàng.

### 2.3 Admin
- Manage Products: Thêm, sửa và quản lý sản phẩm.
- Manage Categories: Quản lý danh mục sản phẩm.
- Manage Product Specifications: Quản lý thông số sản phẩm.
- Manage Inventory: Theo dõi và điều chỉnh tồn kho.
- Manage Orders: Xem và quản lý đơn hàng.
- Manage Payments: Theo dõi trạng thái thanh toán.
- Update Shipping Status: Cập nhật trạng thái giao hàng thủ công.
- Inspect Recovered Goods: Kiểm tra và phân loại hàng hóa được thu hồi.

### 2.4 AUDORA System
- Authentication & Authorization: Xác thực người dùng và kiểm soát quyền truy cập.
- Cart Management: Quản lý giỏ hàng và hợp nhất Guest Cart sau đăng nhập.
- Order Management: Tạo và quản lý vòng đời đơn hàng.
- Payment Processing: Xử lý kết quả thanh toán và xác minh giao dịch.
- Inventory Reservation: Giữ và giải phóng tồn kho theo đơn hàng.
- Inventory Restocking: Cập nhật tồn kho đối với hàng hóa đủ điều kiện nhập lại.
- Order Completion: Tự động hoàn tất đơn hàng theo quy tắc nghiệp vụ.

## 3. MVP Scope Exclusions

- Discount / Coupon.
- Refund processing.
- Return / Replacement workflow.
- Complaint management.
- Shipping Provider API integration.
- Audio Guides / Knowledge Base.
- Buying Guides.

## 4. Document Status

Approved — Confirmed by the project owner.

## 5. Change History

| Version | Date | Changes |
|---|---|---|
| 0.1.0 | 2026-12-12 | Initial System Actors & Roles draft |
| 0.2.0 | 2026-12-12 | Approved decisions incorporated; Guest Checkout enabled; manual shipping and restricted Admin provisioning established |
| 0.3.0 | 2026-12-12 | Added detailed UC-01 draft and initial cart, checkout, and inventory reservation requirements |
| 0.4.0 | 2026-12-12 | Simplified Functional Requirements to role list, one-line functional descriptions, and MVP exclusions; removed detailed use cases and technical specifications |
