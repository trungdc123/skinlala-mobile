# UC-13 — Tự động re-login khi token gần hết hạn

| Field      | Value                                  |
|------------|----------------------------------------|
| **ID**     | UC-13                                  |
| **Tên**    | Tự động re-login                       |
| **Actor**  | A1 Branch Manager, A2 Backend, A3 OS   |
| **Priority** | P0                                   |
| **Status** | Draft                                  |

## Mô tả

Backend **không cung cấp refresh token**. App phải tự gia hạn session bằng cách gọi lại `POST /auth/login` với credential đã lưu trong Secure Storage. Use case này mô tả flow ngầm — user không cần can thiệp.

## Pre-conditions

- User đã đăng nhập trước đó (UC-01) và credential đã được lưu vào Secure Storage
- Có `token` cũ (có thể đã/sắp hết hạn)
- Có internet

## Main flow — Proactive (chủ động, trước khi token hết hạn)

1. App có background tick check mỗi khi:
   - App vào foreground
   - Trước khi gọi 1 request đầu tiên của một màn (Dashboard, Orders, Reports)
2. App decode JWT trong store → đọc field `exp` (Unix timestamp)
3. Tính `remaining = exp - now`
4. Nếu `remaining < 1 giờ` (3600s) → trigger silent re-login (bước 7)
5. Nếu `remaining < 0` → token đã hết hạn → trigger re-login ngay
6. Nếu `remaining >= 1h` → bỏ qua, dùng token hiện tại

7. **Silent re-login:**
   - Đọc `username`, `password` từ Secure Storage
   - (Optional) yêu cầu biometric trước khi đọc
   - Gửi `POST /auth/login` với credential
   - Nhận token mới → lưu vào Secure Storage + Zustand store
   - Tiếp tục request gốc bình thường

## Main flow — Reactive (bị động, khi gặp 401)

1. Bất kỳ request nào trả `401`
2. Axios response interceptor bắt 401
3. Kiểm tra: request này đã retry chưa?
   - Đã retry → propagate lỗi, trigger logout
   - Chưa retry → tiếp bước 4
4. Trigger silent re-login (như bước 7 ở flow Proactive)
5. Re-login thành công:
   - Update `Authorization` header của request gốc với token mới
   - Retry request gốc 1 lần
   - Trả response cho caller
6. Re-login fail:
   - Xóa credential khỏi Secure Storage (tránh dùng password sai liên tục)
   - Trigger logout (UC-12)
   - Điều hướng về Login với toast: "Phiên đăng nhập đã hết hạn, vui lòng đăng nhập lại"

## Single-flight lock

Nhiều request có thể nhận 401 cùng lúc → chỉ được phép có **1 promise re-login** đang chạy. Các request 401 khác phải `await` cùng promise đó.

```ts
let reloginPromise: Promise<string> | null = null

async function refreshToken() {
  if (!reloginPromise) {
    reloginPromise = doRelogin().finally(() => {
      reloginPromise = null
    })
  }
  return reloginPromise
}
```

## Alternative flows

### A1. Không có credential lưu trữ
- Bước 7a: `getGenericPassword()` trả null
- → Trigger logout, về Login screen

### A2. Backend trả 401 cho cả `/auth/login`
- User đã đổi password trên web → credential cũ sai
- → Xóa credential, logout, hiện toast yêu cầu đăng nhập lại

### A3. Mạng lỗi khi re-login
- → Vẫn hiện màn hiện tại với toast "Mất kết nối, đang thử lại"
- Không logout vội — đợi user thử lại hoặc khi mạng phục hồi

### A4. Biometric fail (nếu bật)
- 7b: User cancel biometric prompt
- → Quay về Login screen

### A5. Re-login thành công nhưng `branch_id` đã đổi
- Trường hợp hiếm: user bị reassign branch trên web
- → Cập nhật lại `branchId` trong store + invalidate tất cả query

## Post-conditions

- Token mới được lưu, request gốc thành công
- Hoặc: app về Login state (nếu re-login fail)

## Bảo mật cho credential

| Hạng mục              | Phương án                                                  |
|-----------------------|------------------------------------------------------------|
| Storage               | `react-native-keychain` với `ACCESSIBLE.WHEN_UNLOCKED`     |
| Encryption            | OS-level (Keychain/Keystore) — mã hóa bằng key thiết bị    |
| Biometric protection  | (Khuyến nghị) `accessControl: BIOMETRY_ANY` — yêu cầu vân tay/face mỗi lần đọc credential |
| Logout                | Xóa hoàn toàn — không backup lên iCloud/Google             |

**Lưu ý:** Lưu password trên thiết bị **rủi ro cao hơn refresh token**. Cần communicate với user lúc onboarding ("Bạn đồng ý lưu thông tin đăng nhập để app tự gia hạn phiên không?"). Nếu từ chối → app sẽ logout sau 24h.

## API liên quan

`POST /auth/login` (xem UC-01).

## Implementation note (Axios interceptor)

```ts
// pseudocode
api.interceptors.response.use(
  res => res,
  async error => {
    const { response, config } = error
    if (response?.status !== 401 || config._retry) {
      return Promise.reject(error)
    }
    config._retry = true
    try {
      const newToken = await refreshToken()
      config.headers.Authorization = `Bearer ${newToken}`
      return api.request(config)
    } catch (e) {
      logout() // UC-12
      return Promise.reject(error)
    }
  }
)

// proactive check before sending request
api.interceptors.request.use(async config => {
  if (config.url !== '/auth/login') {
    const token = getToken()
    if (token && willExpireSoon(token, 3600)) {
      const newToken = await refreshToken()
      config.headers.Authorization = `Bearer ${newToken}`
    }
  }
  return config
})
```

## Acceptance Criteria

- [ ] Proactive: token còn < 1h thì auto re-login ngầm
- [ ] Reactive: gặp 401 → re-login + retry request gốc 1 lần
- [ ] 10 request 401 đồng thời → chỉ có 1 lần gọi `/auth/login` (single-flight)
- [ ] Re-login fail → logout sạch, về Login với toast rõ ràng
- [ ] Biometric (nếu bật) phải được trigger trước khi đọc credential
- [ ] Credential bị xóa khi: logout, password sai, user opt-out
- [ ] Test scenario: đổi giờ thiết bị tới sau `exp` → app vẫn re-login OK

## Edge cases

- App ở foreground 24h liên tục → cần cron-like check, không chỉ check khi gọi request
- 2 devices cùng login với 1 account → mỗi device tự refresh độc lập, không xung đột
- User cài app mới sau khi đã reset thiết bị → không có credential trong Keychain (do iCloud không sync) → bắt buộc UC-01

## References

- [system-design.md §7.4](../02-design/system-design.md)
- [UC-01 Login](./UC-01-login.md)
- [UC-12 Logout](./UC-12-logout.md)
