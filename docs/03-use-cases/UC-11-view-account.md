# UC-11 — Xem hồ sơ tài khoản

| Field      | Value                                  |
|------------|----------------------------------------|
| **ID**     | UC-11                                  |
| **Tên**    | Xem hồ sơ tài khoản                    |
| **Actor**  | A1 Branch Manager                      |
| **Priority** | P1                                   |
| **Status** | Draft                                  |

## Mô tả

User xem thông tin tài khoản, branch đang phụ trách, phiên bản app, và các action cá nhân (đổi mật khẩu, đăng xuất).

## Pre-conditions

- User đã đăng nhập, có `user` object trong store (lưu sau UC-01)

## Main flow

1. User chọn tab **Tài khoản**
2. App hiển thị data từ Zustand store (không gọi API thêm):
   - **Avatar** + `full_name` + `username`
   - **Role**: `role.display_name` (vd "Branch Manager")
   - **Email**: `email`
   - **Branch hiện tại**: `branch.name`, `branch.code`, `branch.address`, `branch.phone`
3. Hiển thị các action:
   - **Đổi mật khẩu** → mở WebView trang `/profile` của web app
   - **Cài đặt** → (P2) bật/tắt biometric, dark mode
   - **Về ứng dụng** → version, build, link policy
   - **Đăng xuất** (UC-12)
4. Hiển thị banner nhỏ: "App này chỉ hỗ trợ xem báo cáo. Để chỉnh sửa dữ liệu, vui lòng dùng phiên bản web."

## Alternative flows

### A1. User có nhiều branch
- Mục Branch hiện tại có icon đổi → bấm → bottom sheet chọn branch khác
- Đổi xong → cập nhật `branchId` trong store, invalidate tất cả query

### A2. Đổi mật khẩu
- Mở WebView trỏ tới URL profile của web (cần xác nhận URL chính xác)
- Sau khi đổi, app vẫn dùng password cũ trong Secure Storage → lần re-login tiếp theo sẽ fail → app yêu cầu đăng nhập lại

## Post-conditions

- Không thay đổi gì nếu chỉ xem
- Đổi branch (A1) → store cập nhật, các tab data refetch

## API liên quan

Không gọi API mới. Lấy data từ response của `POST /auth/login` (đã lưu trong store).

## UI note

```
┌────────────────────────────────┐
│ Tài khoản                      │
├────────────────────────────────┤
│      [Avatar]                  │
│   Quản lí chi nhánh Tam Kỳ     │
│   @tk_qlcn                     │
│   ✉ hn9848076+49@gmail.com    │
├────────────────────────────────┤
│ Vai trò                        │
│   Branch Manager               │
├────────────────────────────────┤
│ Chi nhánh                      │
│   TAM KỲ (TK001)               │
│   174 Hùng Vương, ...          │
│   📞 0777608666                │
├────────────────────────────────┤
│ ⚙ Đổi mật khẩu              › │
│ ⚙ Cài đặt                   › │
│ ℹ Về ứng dụng (v1.0.0)       │
├────────────────────────────────┤
│       [Đăng xuất]              │
├────────────────────────────────┤
│ ⚠ App chỉ hỗ trợ xem báo cáo. │
│   Để sửa data, dùng web.       │
└────────────────────────────────┘
```

## Acceptance Criteria

- [ ] Data hiển thị đúng từ login response
- [ ] Đổi mật khẩu mở WebView (hoặc external browser)
- [ ] Banner read-only luôn hiển thị
- [ ] Version từ `package.json` hoặc native version
- [ ] Có nút Đăng xuất (UC-12)

## Edge cases

- User không có `branch_assignments` → hiện "Chưa được gán chi nhánh", chặn truy cập các tab khác
- Avatar URL rỗng → hiện initial của `full_name`

## References

- [system-design.md §5.8](../02-design/system-design.md)
- [UC-12 Logout](./UC-12-logout.md)
