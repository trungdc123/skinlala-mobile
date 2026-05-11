# Product Overview

## 1. Mục tiêu

Xây dựng **mobile app read-only** cho hệ thống quản lý bán hàng Skinlala (đã có web).
Mục tiêu giúp **chủ shop / quản lý chi nhánh** xem báo cáo doanh thu và lịch sử đơn hàng mọi lúc, mọi nơi mà không cần mở web/laptop.

## 2. Phạm vi (Scope)

### In-scope
- Đăng nhập (dùng tài khoản web hiện có)
- Dashboard tổng quan: doanh thu, đơn hàng, AOV, khách hàng theo khoảng thời gian
- Biểu đồ: doanh thu theo ngày, theo giờ, phương thức thanh toán
- Lịch sử đơn hàng (list + search + chi tiết)
- Báo cáo top sản phẩm bán chạy
- Báo cáo top khách hàng
- Đơn nhập hàng nội bộ (chuyển kho)
- Tra cứu sản phẩm
- Hồ sơ tài khoản, đăng xuất

### Out-of-scope
- Tạo / sửa / xóa đơn hàng, sản phẩm, khách hàng
- Quản lý kho, nhập hàng (chỉ xem)
- POS / thanh toán
- Quản lý nhân viên, phân quyền
- Push notification (giai đoạn 2)
- Hoạt động offline (giai đoạn 2)

## 3. Người dùng (Actors)

### Primary actor — Branch Manager
- Người trực tiếp quản lý 1 chi nhánh (ví dụ: tài khoản test `tk_qlcn`, role `branch_manager`)
- Cần xem nhanh số liệu chi nhánh mình phụ trách
- Truy cập từ điện thoại trong giờ làm hoặc ngoài giờ

### Secondary actor — System (backend)
- Trả về JWT khi đăng nhập đúng
- Tự động lọc dữ liệu theo `branch_id` qua header `x-branch-id`
- Không có refresh token endpoint

### Stakeholder
- **Chủ shop / chuỗi:** muốn nắm tình hình kinh doanh không cần ngồi trước máy
- **Backend team:** đang vận hành web, cần đảm bảo API mobile dùng không phá vỡ web

## 4. Giá trị mang lại

| Vấn đề hiện tại                                  | Giải pháp mobile                       |
|--------------------------------------------------|----------------------------------------|
| Phải mở web/laptop mới xem báo cáo               | Mở app, login một chạm                 |
| Khó theo dõi tình hình ngoài giờ                 | Mở app bất cứ lúc nào                  |
| Web không tối ưu trên màn hình nhỏ               | UI mobile-first                        |
| Lo lắng nhân viên thao tác nhầm khi xem báo cáo  | App read-only, không có nút edit/delete|

## 5. Constraint kỹ thuật

- Backend hiện có sẵn 9+ endpoint dùng được (xem `04-api/`)
- **Không có refresh token** → app phải tự re-login bằng credential lưu trong Secure Storage
- Hỗ trợ iOS + Android (single codebase: React Native)
- Mỗi user thường gắn với 1 `branch_id` qua `branch_assignments`

## 6. Success metrics

- ≥ 80% Branch Manager mở app ít nhất 3 lần/tuần sau khi launch
- Cold start < 3s, dashboard load < 2s
- Crash-free rate > 99.5%
- Login success rate > 99%

## 7. Tham chiếu

- Thiết kế hệ thống: [system-design.md](../02-design/system-design.md)
- Use cases: [README](../03-use-cases/README.md)
- Roadmap: [workplan.md](../05-planning/workplan.md)
