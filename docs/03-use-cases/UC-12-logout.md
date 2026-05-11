# UC-12 — Đăng xuất

| Field      | Value                                  |
|------------|----------------------------------------|
| **ID**     | UC-12                                  |
| **Tên**    | Đăng xuất                              |
| **Actor**  | A1 Branch Manager, A3 Mobile OS        |
| **Priority** | P1                                   |
| **Status** | Draft                                  |

## Mô tả

User đăng xuất khỏi app. Toàn bộ data nhạy cảm (token, credential, cache) bị xóa khỏi thiết bị.

## Pre-conditions

- User đang ở tab Tài khoản (UC-11)
- Có session active

## Main flow

1. User bấm nút **Đăng xuất**
2. App hiện confirm dialog: "Bạn có chắc muốn đăng xuất?"
3. User bấm **Đăng xuất** trong dialog
4. App thực hiện cleanup:
   - Xóa `token` khỏi Secure Storage
   - Xóa `username`, `password` khỏi Secure Storage
   - Reset Zustand store: `user = null`, `branchId = null`, `token = null`
   - Clear toàn bộ TanStack Query cache (`queryClient.clear()`)
   - Reset FilterStore về default
5. App điều hướng về màn Login (UC-01), kèm fade transition

## Alternative flows

### A1. User huỷ
- 3a. Bấm **Hủy** → đóng dialog, không làm gì

### A2. Logout từ chỗ khác (token bị invalidate trên server)
- Nếu sau này backend có endpoint logout server-side, app gọi `POST /auth/logout` trước khi cleanup local. Hiện chưa có.

### A3. Auto-logout do token hết hạn nhiều lần
- Nếu UC-13 (re-login) fail → trigger UC-12 tự động

## Post-conditions

- Secure Storage không còn token, credential
- Store rỗng
- Cache rỗng
- App ở màn Login

## API liên quan

Hiện chưa có endpoint `POST /auth/logout`. Mọi cleanup là client-side.

## UI note

```
┌────────────────────────────────┐
│         Đăng xuất?             │
│                                │
│  Bạn có chắc muốn đăng xuất    │
│  khỏi tài khoản này?           │
│                                │
│  [Hủy]      [Đăng xuất]        │
└────────────────────────────────┘
```

## Acceptance Criteria

- [ ] Confirm dialog trước khi logout (tránh tap nhầm)
- [ ] Token bị xóa khỏi Secure Storage (verify bằng react-native-keychain.getGenericPassword())
- [ ] Credential (username/password) bị xóa
- [ ] Mở lại app sau logout → hiện màn Login (không bypass)
- [ ] TanStack Query cache rỗng (mở Dashboard sẽ phải gọi lại API)
- [ ] Không có lỗi state khi quay về Login

## Edge cases

- Logout giữa lúc 1 request đang chạy → cancel request, không hiển thị lỗi 401 sau đó
- Logout khi offline → vẫn cleanup local, không phụ thuộc backend
- User logout xong → đăng nhập user khác → đảm bảo không còn cache data của user cũ

## References

- [UC-11 Account](./UC-11-view-account.md)
- [UC-01 Login](./UC-01-login.md)
- [UC-13 Auto Re-login](./UC-13-auto-relogin.md)
