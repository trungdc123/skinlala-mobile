# Workplan: Mobile App Quản Lý Bán Hàng (Read-Only)

## 1. Tổng quan dự án

**Mục tiêu:** Chuyển một phần chức năng từ web app quản lý bán hàng sang mobile app dạng **read-only** (chỉ xem, không sửa/xóa dữ liệu).

**Phạm vi mobile app:**
- Thống kê doanh thu (dashboard)
- Filter theo ngày / khoảng thời gian
- Xem lịch sử đơn hàng
- Xem chi tiết đơn hàng

**Không có trong phạm vi:**
- Tạo/sửa/xóa đơn hàng
- Quản lý sản phẩm, kho, khách hàng
- Quản lý nhân viên, phân quyền nâng cao

---

## 2. Kiến trúc tổng thể

```
┌─────────────────┐         ┌─────────────────┐         ┌─────────────────┐
│   Mobile App    │  HTTPS  │   Backend API   │   DB    │   Database      │
│  (iOS/Android)  │ ──────► │   (REST/GraphQL)│ ──────► │   (existing)    │
│   Read-Only     │         │   + Auth        │         │                 │
└─────────────────┘         └─────────────────┘         └─────────────────┘
                                     ▲
                                     │
                            ┌─────────────────┐
                            │   Web App       │
                            │   (existing)    │
                            └─────────────────┘
```

**Lưu ý quan trọng:** Backend API cần được mở rộng để phục vụ mobile, nhưng mobile chỉ dùng các endpoint **GET** (read-only).

---

## 3. Technology Stack đề xuất

### Lựa chọn 1: React Native (khuyến nghị)
- **Ưu:** Một codebase cho cả iOS + Android, cộng đồng lớn, dễ tuyển dev
- **Nhược:** Performance hơi kém native với animation phức tạp
- **Stack:**
  - React Native + TypeScript
  - React Navigation
  - TanStack Query (data fetching + cache)
  - Victory Native / React Native Chart Kit (biểu đồ)
  - AsyncStorage (lưu token)

### Lựa chọn 2: Flutter
- **Ưu:** UI mượt, hiệu năng tốt, single codebase
- **Nhược:** Dart ít phổ biến hơn

### Lựa chọn 3: Native (Swift + Kotlin)
- **Ưu:** Performance tốt nhất
- **Nhược:** Phải duy trì 2 codebase, chi phí cao

> **Khuyến nghị:** React Native nếu team đã quen JS/TS từ web app.

---

## 4. Phân rã tính năng (Features)

### F1. Authentication
- Đăng nhập bằng tài khoản hiện có trên web
- Lưu JWT token
- Auto-logout khi token hết hạn
- (Optional) Sinh trắc học (FaceID/Fingerprint) để mở app

### F2. Dashboard / Thống kê doanh thu
- Tổng doanh thu hôm nay / tuần / tháng / năm
- Biểu đồ cột / đường theo thời gian
- Top sản phẩm bán chạy
- Số lượng đơn hàng theo trạng thái
- So sánh với kỳ trước (% tăng/giảm)

### F3. Filter theo ngày
- Date range picker
- Preset nhanh: Hôm nay, Hôm qua, 7 ngày, 30 ngày, Tháng này, Quý này
- Filter áp dụng cho cả dashboard và lịch sử đơn

### F4. Lịch sử đơn hàng
- Danh sách đơn hàng (pagination / infinite scroll)
- Search theo mã đơn / tên khách
- Filter theo trạng thái (mới, đã thanh toán, hủy, ...)
- Filter theo ngày
- Sort theo ngày / giá trị

### F5. Chi tiết đơn hàng
- Thông tin khách hàng
- Danh sách sản phẩm
- Tổng tiền, giảm giá, phí ship
- Lịch sử trạng thái đơn
- (Read-only — không có nút sửa/xóa)

### F6. Settings
- Đổi mật khẩu (mở web view hoặc gọi API)
- Đăng xuất
- Thông tin app, version

---

## 5. Backend API cần chuẩn bị

### Endpoints cần có (tất cả đều là GET):
```
POST   /api/auth/login              // login
POST   /api/auth/refresh            // refresh token
GET    /api/auth/me                 // user info

GET    /api/dashboard/summary       // ?from=YYYY-MM-DD&to=YYYY-MM-DD
GET    /api/dashboard/revenue-chart // ?from&to&groupBy=day|week|month
GET    /api/dashboard/top-products  // ?from&to&limit=10

GET    /api/orders                  // ?from&to&status&page&pageSize&search
GET    /api/orders/:id              // chi tiết đơn hàng
```

### Yêu cầu kỹ thuật backend:
- **Bảo mật:** JWT + refresh token, HTTPS bắt buộc
- **Phân quyền:** Đảm bảo user không truy cập được dữ liệu shop khác
- **Rate limit:** Tránh abuse từ mobile
- **Pagination chuẩn:** Trả về `{ data, total, page, pageSize }`
- **Response time:** < 500ms cho các API dashboard
- **CORS / Mobile headers:** Cho phép request từ app

---

## 6. Các giai đoạn triển khai (Phases)

### Phase 0: Chuẩn bị (1 tuần)
- [ ] Chốt tech stack
- [ ] Audit backend hiện tại — xác định API nào đã có, API nào cần build mới
- [ ] Setup repo mobile, CI/CD cơ bản
- [ ] Thiết kế Figma cho 6 màn hình chính
- [ ] Lập danh sách dependency / service cần thiết (Apple Dev Account, Google Play Console)

### Phase 1: Backend API (2 tuần) — *song song Phase 2*
- [ ] Thiết kế API contract (OpenAPI/Swagger)
- [ ] Implement các endpoint còn thiếu
- [ ] Auth flow (JWT + refresh token)
- [ ] Tối ưu query thống kê (index DB, cache nếu cần)
- [ ] Test API bằng Postman / Insomnia
- [ ] Deploy staging environment

### Phase 2: Mobile App MVP (3-4 tuần)
- [ ] Setup project + navigation
- [ ] Màn hình Login + Auth flow
- [ ] Màn hình Dashboard (số liệu + 1 biểu đồ)
- [ ] Date range picker component
- [ ] Màn hình Lịch sử đơn (list + pagination)
- [ ] Màn hình Chi tiết đơn
- [ ] Màn hình Settings + Logout
- [ ] Error handling, loading states
- [ ] Pull-to-refresh

### Phase 3: Hoàn thiện UX (1-2 tuần)
- [ ] Biểu đồ nâng cao (so sánh kỳ, top sản phẩm)
- [ ] Search trong lịch sử đơn
- [ ] Skeleton loading
- [ ] Empty states
- [ ] Dark mode (optional)
- [ ] Sinh trắc học (optional)
- [ ] Đa ngôn ngữ (nếu cần)

### Phase 4: Testing & QA (1-2 tuần)
- [ ] Unit test các logic quan trọng
- [ ] Test trên nhiều thiết bị (iOS, Android, các kích thước màn hình)
- [ ] Test offline / mạng yếu
- [ ] Test bảo mật (token storage, HTTPS, không log sensitive data)
- [ ] Performance test (cold start, scroll list dài)
- [ ] UAT với 2-3 user thật

### Phase 5: Phát hành (1 tuần)
- [ ] Tạo icon, splash screen
- [ ] Chuẩn bị screenshots, mô tả store
- [ ] Privacy Policy + Terms (bắt buộc cho store)
- [ ] Submit Apple App Store
- [ ] Submit Google Play Store
- [ ] Setup crash reporting (Sentry / Firebase Crashlytics)
- [ ] Setup analytics (Firebase Analytics / Mixpanel)

### Phase 6: Vận hành (liên tục)
- [ ] Theo dõi crash, performance
- [ ] Thu feedback user
- [ ] Cập nhật version định kỳ

---

## 7. Timeline tổng

| Giai đoạn        | Thời gian | Ghi chú                   |
|------------------|-----------|---------------------------|
| Phase 0          | 1 tuần    | Chuẩn bị                  |
| Phase 1 + 2      | 4 tuần    | Backend & Mobile song song|
| Phase 3          | 2 tuần    | Hoàn thiện                |
| Phase 4          | 2 tuần    | QA                        |
| Phase 5          | 1 tuần    | Submit store              |
| **Tổng**         | **~10 tuần** | (~2.5 tháng)           |

---

## 8. Nhân sự đề xuất

| Vai trò             | Số lượng | Ghi chú                                |
|---------------------|----------|----------------------------------------|
| Mobile developer    | 1-2      | React Native / Flutter                 |
| Backend developer   | 1        | Mở rộng API (có thể là dev web hiện tại)|
| UI/UX designer      | 1        | Part-time, làm Figma                   |
| QA                  | 1        | Part-time, giai đoạn cuối              |
| PM / điều phối      | 1        | Có thể kiêm nhiệm                      |

---

## 9. Rủi ro và phương án xử lý

| Rủi ro                                          | Mức độ | Phương án                                          |
|-------------------------------------------------|--------|----------------------------------------------------|
| API thống kê chậm trên data lớn                 | Cao    | Cache + pre-aggregate, materialized views          |
| App bị reject ở App Store                       | Trung  | Đọc kỹ guideline, chuẩn bị Privacy Policy đầy đủ   |
| Token bảo mật không tốt → leak                  | Cao    | Dùng Keychain (iOS) / Keystore (Android), HTTPS    |
| User nhầm app có thể chỉnh sửa                  | Thấp   | UI rõ ràng, không có nút edit/delete               |
| Khác biệt UI iOS vs Android                     | Trung  | Test sớm trên cả 2 platform                        |
| Backend down → app không dùng được              | Cao    | Cache offline cho dữ liệu cũ, error message rõ     |

---

## 10. Bảo mật (quan trọng vì là app tài chính)

- HTTPS bắt buộc, certificate pinning (optional nhưng khuyến nghị)
- JWT token lưu trong Secure Storage (Keychain/Keystore)
- Refresh token rotation
- Auto-logout sau X phút không hoạt động
- Không log dữ liệu nhạy cảm (doanh thu, thông tin khách)
- Obfuscate code khi build production
- Disable screenshot ở màn hình nhạy cảm (optional)

---

## 11. Chi phí dự kiến (tham khảo)

| Hạng mục                       | Chi phí           |
|--------------------------------|-------------------|
| Apple Developer Account        | $99/năm           |
| Google Play Console            | $25 (1 lần)       |
| Server backend (nếu cần thêm)  | Tùy quy mô        |
| Crashlytics / Analytics        | Miễn phí (Firebase)|
| Push notification (nếu cần)    | Miễn phí (FCM)    |
| Nhân sự                        | Phần lớn chi phí  |

---

## 12. Bước tiếp theo (Action items)

1. **Chốt tech stack** — họp team quyết định React Native / Flutter / Native
2. **Audit backend** — xem API hiện tại có thể tái sử dụng bao nhiêu
3. **Thiết kế UI/UX** — bắt đầu với Figma cho 6 màn hình
4. **Lập sprint plan chi tiết** cho Phase 1 + 2
5. **Đăng ký developer account** (Apple + Google) ngay từ đầu vì duyệt mất thời gian
