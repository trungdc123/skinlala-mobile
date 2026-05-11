# UC-01 — Đăng nhập

| Field      | Value                                  |
|------------|----------------------------------------|
| **ID**     | UC-01                                  |
| **Tên**    | Đăng nhập                              |
| **Actor**  | A1 Branch Manager, A2 Backend, A3 OS   |
| **Priority** | P0                                   |
| **Status** | Draft                                  |

## Mô tả

User mở app lần đầu (hoặc sau khi logout) và đăng nhập bằng `username` + `password` của tài khoản web hiện có. Sau khi đăng nhập thành công, hệ thống lưu JWT vào Secure Storage và đưa user vào màn Dashboard.

## Pre-conditions

- App đã được cài đặt
- Thiết bị có kết nối internet
- User đã có tài khoản trên hệ thống web (ít nhất 1 `branch_assignment`)
- Chưa có session active (token cũ đã hết hạn hoặc đã logout)

## Main flow (Happy path)

1. User mở app
2. App kiểm tra Secure Storage → không có token hợp lệ → hiển thị màn Login
3. User nhập `username`, `password`
4. User bấm nút **Đăng nhập**
5. App validate form ở client (không trống, độ dài tối thiểu)
6. App gửi `POST /api/v1/auth/login` với body `{ username, password }`
7. Backend trả về `200` kèm `{ token, user }`
8. App:
   - Lưu `token` vào Secure Storage
   - Lưu `username` + `password` vào Secure Storage (phục vụ UC-13)
   - Lưu `user` + `branchId = user.branch_assignments[0].branch_id` vào Zustand store
9. App điều hướng đến tab **Dashboard**, hiển thị data hôm nay

## Alternative flows

### A1. User để trống field
- 5a. App hiển thị inline error "Vui lòng nhập username/password"
- Không gửi request

### A2. Sai credential
- 7a. Backend trả `401 Unauthorized`
- App hiển thị toast "Sai tài khoản hoặc mật khẩu"
- Form vẫn giữ nguyên username, xóa password

### A3. Mạng lỗi / server timeout
- 7b. App hiển thị banner lỗi với nút "Thử lại"
- Bấm Thử lại → quay lại bước 6

### A4. User có nhiều branch
- 8a. `branch_assignments.length > 1`
- App hiển thị bottom sheet chọn branch trước khi vào Dashboard
- Branch được chọn → lưu vào store, dùng cho header `x-branch-id`

### A5. User đã có token còn hạn (mở app lại)
- 2a. Có token hợp lệ → bỏ qua UC-01, vào thẳng Dashboard

## Post-conditions

- Secure Storage chứa: `token`, `username`, `password`
- Zustand store chứa: `user`, `branchId`, `token`
- App ở màn Dashboard

## API liên quan

### `POST /api/v1/auth/login`

**Request body:**
```json
{ "username": "tk_qlcn", "password": "Tkmanager@123" }
```

**Response 200:**
```json
{
  "token": "eyJhbGciOi...",
  "user": {
    "id": 55,
    "username": "tk_qlcn",
    "full_name": "Quản lí chi nhánh Tam Kỳ",
    "role": { "name": "branch_manager", "display_name": "Branch Manager" },
    "branch_assignments": [
      { "branch_id": 28, "branch": { "id": 28, "name": "TAM KỲ", "code": "TK001", "address": "..." } }
    ]
  }
}
```

**Response 401:** Sai credential.

## UI note

- 1 logo + tên app
- 2 input: username (text), password (secure text, có icon eye toggle)
- 1 button **Đăng nhập** (full width, disabled khi đang loading)
- Link "Quên mật khẩu" → mở WebView trang reset mật khẩu của web
- Footer: phiên bản app

## Acceptance Criteria

- [ ] Mở app lần đầu → hiển thị màn Login
- [ ] Nhập đúng credential → vào Dashboard, hiển thị data branch của user
- [ ] Nhập sai → toast error rõ ràng, không crash
- [ ] Mạng lỗi → có nút retry, không bị treo
- [ ] Token được lưu trong Secure Storage (không phải AsyncStorage thường)
- [ ] Mở lại app khi token còn hạn → bypass login
- [ ] Eye toggle hiển thị/ẩn password hoạt động

## Edge cases

- User đổi password trên web → lần re-login tiếp theo sẽ fail (xem UC-13)
- User bị deactivate (`is_active=false`) — chưa biết backend trả error gì, cần xác nhận
- Token rất cũ trong Secure Storage → app cần check `exp` trước khi dùng

## References

- [system-design.md §5.1](../02-design/system-design.md)
- [UC-13 Auto Re-login](./UC-13-auto-relogin.md)
