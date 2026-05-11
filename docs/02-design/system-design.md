# System Design — Mobile App Quản Lý Bán Hàng (Read-Only)

**Project:** Skinlala Sales Mobile App
**Backend base URL:** `https://skinlala.digital-free.store/api/v1`
**Ngày tạo:** 2026-04-26
**Phạm vi:** App mobile chỉ xem (read-only), tận dụng các API hiện có của hệ thống web.

---

## 1. Kết quả test API

Tất cả 9 endpoint trong file `API` đã được test thành công với tài khoản `tk_qlcn` (role: `branch_manager`, `branch_id: 28`).

| # | Endpoint                                       | Method | Mục đích                              | Trạng thái |
|---|------------------------------------------------|--------|---------------------------------------|------------|
| 1 | `/auth/login`                                  | POST   | Đăng nhập, trả về JWT token           | OK         |
| 2 | `/sales/orders`                                | GET    | Danh sách đơn hàng (có pagination + statistics) | OK |
| 2b| `/sales/orders/:id`                            | GET    | Chi tiết đơn hàng                     | OK         |
| 3 | `/internal-purchase-orders`                    | GET    | Đơn nhập hàng nội bộ (chuyển kho)     | OK         |
| 4 | `/products`                                    | GET    | Danh sách sản phẩm                    | OK         |
| 5 | `/reports/sales-summary`                       | GET    | Tổng hợp doanh thu theo ngày/tuần/tháng| OK         |
| 6 | `/reports/sales-by-product`                    | GET    | Top sản phẩm bán chạy                 | OK         |
| 7 | `/reports/sales-by-customer`                   | GET    | Top khách hàng                        | OK         |
| 8 | `/reports/hourly-trends`                       | GET    | Doanh thu theo giờ trong ngày         | OK         |
| 9 | `/reports/payment-methods`                     | GET    | Phân bổ phương thức thanh toán        | OK         |

### 1.1 Đặc điểm chung của API

**Authentication:**
- Header: `Authorization: Bearer <JWT>`
- Header bắt buộc cho hầu hết API: `x-branch-id: <branch_id>`
- Token chứa: `user_id`, `role`, `exp` (~24h), `iat`
- Token mẫu hết hạn sau ~24h kể từ `iat`

**Common query params cho reports:**
- `start_date`, `end_date` (format `YYYY-MM-DD`)
- `branch_id` (số nguyên, lấy từ `branch_assignments[0].branch_id` của user)
- `limit`, `page` cho pagination
- `sort_by` cho các bảng xếp hạng

**Response format:**
- Reports: `{ "report": [...] }`
- `/sales/orders`: `{ "data": { "orders": [...], "pagination": {limit, page, total}, "statistics": {total_orders, total_completed_orders, total_refunded_orders, total_revenue, avg_order_value} }, "message": "..." }` — có sẵn cả pagination và statistics, **rất tiện cho dashboard**
- `/sales/orders/:id`: `{ "data": { ...order } }`
- `/internal-purchase-orders`: `{ "orders": [...], "limit": n }`
- `/products`: `{ "products": [...] }`

**Filter của `/sales/orders` (đã xác nhận):**
- `branch_id`, `start_date`, `end_date`
- `status` (giá trị thấy trong data: `PAID`. Các giá trị khác cần xác nhận: `PENDING`, `CANCELLED`, `REFUNDED`, `CONFIRMED`...)
- `payment_status` (`PAID`, ...)
- `search` (tìm theo `order_number` — vd `search=2026` match các đơn `20260426-...`)
- `page`, `limit`

---

## 2. Kiến trúc hệ thống

```
┌──────────────────────────┐
│   Mobile App             │
│   (React Native + TS)    │
│                          │
│  ┌────────────────────┐  │
│  │ UI Layer (Screens) │  │
│  └─────────┬──────────┘  │
│            │             │
│  ┌─────────▼──────────┐  │
│  │ State (Zustand)    │  │   ←── Auth state, branch_id, user
│  │ + TanStack Query   │  │   ←── Server cache, retry, polling
│  └─────────┬──────────┘  │
│            │             │
│  ┌─────────▼──────────┐  │
│  │ API Client (axios) │  │   ←── Interceptors: token, x-branch-id, refresh, error
│  └─────────┬──────────┘  │
│            │             │
│  ┌─────────▼──────────┐  │
│  │ Secure Storage     │  │   ←── Keychain/Keystore lưu JWT
│  └────────────────────┘  │
└────────────┬─────────────┘
             │ HTTPS
             ▼
┌──────────────────────────────────────────────────┐
│  Backend (existing)                              │
│  https://skinlala.digital-free.store/api/v1     │
│                                                  │
│  /auth        /sales/*     /reports/*           │
│  /products    /internal-purchase-orders          │
└──────────────────────────────────────────────────┘
```

**Nguyên tắc:**
- Mobile **không có backend riêng**, gọi thẳng API hiện có.
- Mobile **chỉ gọi GET** (trừ `POST /auth/login`).
- Toàn bộ logic phân quyền + lọc theo branch do backend xử lý qua header `x-branch-id`.

---

## 3. Mapping API → Tính năng

| Tính năng (Screen)               | API sử dụng                                             |
|----------------------------------|---------------------------------------------------------|
| **Login**                        | `POST /auth/login`                                      |
| **Dashboard tổng quan**          | `GET /reports/sales-summary` (group_by=daily)           |
|                                  | `GET /reports/payment-methods`                          |
|                                  | `GET /reports/hourly-trends`                            |
| **Top sản phẩm bán chạy**        | `GET /reports/sales-by-product`                         |
| **Top khách hàng**               | `GET /reports/sales-by-customer`                        |
| **Lịch sử đơn hàng**             | `GET /sales/orders` (date range, `search`, pagination)  |
| **Chi tiết đơn hàng**            | `GET /sales/orders/:id` (đã xác nhận có endpoint riêng)  |
| **Danh sách sản phẩm**           | `GET /products` (có search)                             |
| **Đơn nhập hàng (chuyển kho)**   | `GET /internal-purchase-orders`                         |
| **Profile / Branch info**        | Lấy từ response của `/auth/login`                       |

---

## 4. Cấu trúc màn hình (Information Architecture)

```
┌─ Login Screen
│
└─ Main Tabs (BottomTabs)
   ├─ Tab 1: Dashboard (Trang chủ)
   │   ├── KPI Cards (today/week/month)
   │   ├── Date Range Filter
   │   ├── Revenue Chart (line, theo ngày)
   │   ├── Hourly Trend Chart (bar, theo giờ — chỉ khi 1 ngày)
   │   └── Payment Methods (pie chart)
   │
   ├─ Tab 2: Đơn hàng
   │   ├── Filter (date range, search)
   │   ├── Order List (infinite scroll)
   │   └── Order Detail (modal/screen)
   │
   ├─ Tab 3: Báo cáo
   │   ├── Top sản phẩm bán chạy (sort: quantity_sold | total_revenue | gross_profit)
   │   ├── Top khách hàng (sort: total_spent | order_count)
   │   └── Đơn nhập hàng (chuyển kho)
   │
   ├─ Tab 4: Sản phẩm (tra cứu)
   │   ├── Search bar
   │   └── Product List
   │
   └─ Tab 5: Tài khoản
       ├── User info, branch info
       ├── Đổi mật khẩu (mở web view)
       └── Đăng xuất
```

---

## 5. Chi tiết các màn hình

### 5.1 Login

**Input:** username, password
**API:** `POST /auth/login`
**Xử lý sau khi nhận response:**
1. Lưu `token` vào Secure Storage (Keychain/Keystore)
2. Lưu `user` object vào state (Zustand)
3. Lấy `branch_id` từ `user.branch_assignments[0].branch_id` → lưu để gắn vào header `x-branch-id` cho mọi request sau
4. Điều hướng vào Main Tabs

**Edge cases:**
- User có nhiều branch → cho chọn branch (hiện tại tài khoản test chỉ có 1)
- Sai password → hiện toast lỗi
- Mạng yếu → retry button

### 5.2 Dashboard

**Mặc định:** Hiển thị data **hôm nay**.

**KPI Cards (top section):**
Lấy từ `GET /reports/sales-summary?start_date=X&end_date=X&branch_id=Y&group_by=daily`:
- Tổng doanh thu (`final_revenue` hoặc tổng `gross_sales`)
- Số đơn hàng (`total_orders`)
- AOV — Giá trị đơn TB (`average_order_value`)
- Số khách hàng (`unique_customers`)

So sánh với kỳ trước → gọi thêm 1 lần API với khoảng thời gian trước đó.

**Revenue Chart:**
- Biểu đồ đường, mỗi điểm là 1 ngày (hoặc tuần/tháng tùy `group_by`)
- Nguồn: `report[]` từ `sales-summary`

**Hourly Trends (chỉ hiện khi user chọn 1 ngày duy nhất):**
- Biểu đồ cột, trục X là `hour` (0–23), trục Y là `total_revenue`
- Nguồn: `GET /reports/hourly-trends`

**Payment Methods:**
- Pie chart hiển thị `Cash` vs `Bank Transfer`
- Hiển thị `percentage` và `total_sales`
- Nguồn: `GET /reports/payment-methods`

**Date Range Filter (component dùng chung):**
- Presets: Hôm nay, Hôm qua, 7 ngày, 30 ngày, Tháng này, Tháng trước, Tùy chỉnh
- Khi đổi → invalidate query, refetch

### 5.3 Lịch sử đơn hàng

**API list:** `GET /sales/orders?branch_id=&start_date=&end_date=&status=&payment_status=&search=&page=&limit=20`

**Header summary (lấy từ `data.statistics` của response):**
- Tổng đơn: `total_orders`
- Doanh thu: `total_revenue`
- Đơn hoàn thành: `total_completed_orders`
- Đơn hoàn trả: `total_refunded_orders`
- AOV: `avg_order_value`

> Tiện lợi: backend đã tính sẵn statistics theo filter hiện tại — không cần gọi API riêng cho summary của list.

**List item hiển thị:**
- `order_number` (vd: `20260426-6448`)
- `order_date` (format giờ:phút)
- `total_amount` (định dạng VND)
- Badge `status` / `payment_status` (PAID / PENDING / CANCELLED…)
- Người tạo: `created_by.full_name`

**Filter & Search (MVP):**
- Date range (`start_date`, `end_date`)
- Search theo mã đơn (`search` query param — server-side, đã xác nhận hoạt động)
- *Filter theo `status` / `payment_status` tạm thời chưa làm — sẽ bổ sung sau khi backend cung cấp enum đầy đủ*

**Pagination:** Infinite scroll, dùng `data.pagination.total` để biết khi nào hết.

**API detail:** `GET /sales/orders/:id` → `{ "data": { ...order } }`

**Order Detail screen:**
- Header: `order_number`, `order_date`, status badge
- Customer info (nếu có `customer_id`, `contact_person`, `company_name`)
- Items list: `product_name`, `product_sku`, `unit.name`, đơn giá, số lượng, thành tiền
- Tổng kết: `sub_total`, `discount_amount`, `product_discount_amount`, `cart_discount_amount`, `tax_amount`, `total_amount`, `paid_amount`, `cash_received`, `change_amount`
- Loyalty: `loyalty_points_earned`, `loyalty_points_used`
- Coupon: `coupon_code`, `applied_promotions`
- Notes: `notes`, `internal_notes`
- Created by: `created_by.full_name`

### 5.4 Top sản phẩm bán chạy

**API:** `GET /reports/sales-by-product?start_date=&end_date=&branch_id=&limit=100&sort_by=quantity_sold`

**Sort options:**
- `quantity_sold` — Số lượng bán
- `total_revenue` — Doanh thu
- `gross_profit` — Lợi nhuận gộp
- `order_count` — Số đơn

**List item:**
- `product_name`, `product_code`, `category_name`
- `quantity_sold`, `total_revenue`, `gross_profit` (`profit_margin`%)
- `available_quantity` (tồn kho hiện tại)
- Rank #1, #2, #3 với badge

### 5.5 Top khách hàng

**API:** `GET /reports/sales-by-customer?start_date=&end_date=&branch_id=&limit=50&sort_by=total_spent`

**Sort options:**
- `total_spent`, `order_count`, `avg_order_value`, `items_purchased`

**List item:**
- `customer_name`, `customer_phone`
- `total_spent`, `order_count`, `avg_order_value`
- `last_purchase_date`

### 5.6 Đơn nhập hàng (chuyển kho)

**API:** `GET /internal-purchase-orders?page=1&limit=20`

**List item:**
- `order_number` (vd: `IPO-20260425-93946`)
- `source_branch.name` → `dest_branch.name`
- `status` (PENDING, COMPLETED, …)
- `total_amount`, `paid_amount`, `debt_amount`
- Created by, ngày tạo

### 5.7 Sản phẩm (tra cứu)

**API:** `GET /products?page=1&per_page=20&search=<keyword>`

**List item:**
- `name`, `sku`, `barcode`
- `price` (giá bán)
- `category.name`, `supplier.name`
- `is_active` badge

### 5.8 Tài khoản

- Avatar + `full_name` + `username`
- Role: `role.display_name`
- Branch hiện tại: `branch.name`, `branch.code`, địa chỉ
- Đổi mật khẩu → mở WebView của trang web
- Đăng xuất → xóa token, về Login

---

## 6. State Management

### 6.1 Global state (Zustand)

```ts
type AuthStore = {
  token: string | null
  user: User | null
  branchId: number | null
  setAuth: (data: LoginResponse) => void
  logout: () => void
}

type FilterStore = {
  dateRange: { from: Date; to: Date }
  preset: 'today' | 'yesterday' | '7d' | '30d' | 'thisMonth' | 'custom'
  setDateRange: (range, preset) => void
}
```

### 6.2 Server state (TanStack Query)

Query key chuẩn:
```
['sales-summary', branchId, from, to, groupBy]
['hourly-trends', branchId, from, to]
['payment-methods', branchId, from, to]
['sales-by-product', branchId, from, to, sortBy]
['sales-by-customer', branchId, from, to, sortBy]
['orders', branchId, from, to, page, search]
['order-detail', orderId]
['products', search, page]
['ipo', page]
```

**Cache strategy:**
- `staleTime: 5 phút` cho dashboard (data ít đổi)
- `staleTime: 30s` cho danh sách đơn (đơn mới có thể được tạo bởi web app)
- Pull-to-refresh → `refetch()`
- App vào foreground → invalidate query có `staleTime` đã hết

---

## 7. API Client Layer

### 7.1 Cấu trúc

```
src/api/
  ├── client.ts         # axios instance + interceptors
  ├── endpoints.ts      # constants
  ├── types.ts          # TS types từ response API
  ├── auth.ts           # login()
  ├── orders.ts         # getOrders()
  ├── reports.ts        # getSalesSummary(), getHourlyTrends(), ...
  ├── products.ts
  └── ipo.ts
```

### 7.2 Axios interceptors

**Request interceptor:**
- Tự động gắn `Authorization: Bearer <token>` từ Zustand store
- Tự động gắn `x-branch-id: <branchId>` cho mọi request trừ `/auth/*`

**Response interceptor:**
- Nếu `401` → trigger silent re-login (xem 7.4), retry request gốc 1 lần. Nếu re-login fail → logout về Login screen.
- Nếu `5xx` → toast lỗi chung, retry sau
- Log lỗi (không log body chứa data nhạy cảm)

### 7.4 Auto re-login (thay cho refresh token)

Backend không cung cấp refresh endpoint, vì vậy mobile sẽ tự gia hạn token bằng cách **gọi lại `/auth/login`** với credential đã lưu.

**Cách lưu credential an toàn:**
- Lưu `username` + `password` trong **Secure Storage** (Keychain iOS / Keystore Android, qua `react-native-keychain`)
- Mã hóa ở mức OS — không nằm trong AsyncStorage thông thường
- (Khuyến nghị) bảo vệ bằng biometric trước khi đọc credential ra để re-login

**Logic gia hạn — 2 trigger:**

1. **Proactive (chủ động):** Decode JWT, đọc `exp`. Nếu `exp - now < 1 giờ`, kích hoạt re-login ngầm.
   - Check vào các thời điểm: app vào foreground, trước mỗi request "nặng" của dashboard.
2. **Reactive (bị động):** Khi nhận `401` từ bất kỳ request nào → re-login → retry request gốc đúng 1 lần (chống vòng lặp vô hạn).

**Flow:**
```
[Request] → 401 → [Đọc credential từ Keychain]
                        │
                        ├─ Có credential → POST /auth/login → token mới → lưu lại → retry request gốc
                        │     └─ Nếu login lại fail (sai pass do user đổi): xóa credential, về Login screen
                        └─ Không có credential → về Login screen
```

**Ràng buộc:**
- Nếu user đổi password trên web → re-login fail → app yêu cầu nhập lại
- Single-flight lock: chỉ cho phép 1 re-login chạy tại 1 thời điểm. Các request 401 đồng thời phải chờ promise re-login đó (không được gọi nhiều lần)
- Không lưu credential trên thiết bị nếu user tick "không nhớ tôi" (nếu có UI này)

### 7.3 TypeScript types (rút gọn)

```ts
// Login response
type LoginResponse = {
  token: string
  user: {
    id: number
    username: string
    full_name: string
    role: { name: string; display_name: string; level: number }
    branch_assignments: Array<{
      branch_id: number
      branch: { id: number; name: string; code: string; address: string }
    }>
  }
}

// Sales Summary
type SalesSummary = {
  period: string  // ISO date
  branch_name: string
  total_orders: number
  completed_orders: number
  cancelled_orders: number
  refunded_orders: number
  gross_sales: number
  net_sales: number
  total_discounts: number
  final_revenue: number
  total_refunds: number
  unique_customers: number
  average_order_value: number
}

// Hourly Trend
type HourlyTrend = {
  hour: number  // 0-23
  total_order_count: number
  total_revenue: number
  total_items_sold: number
  total_customers: number
}

// Payment Method
type PaymentMethodReport = {
  payment_method: 'Cash' | 'Bank Transfer' | string
  total_sales: number
  order_count: number
  percentage: number
}

// Top Product
type ProductSale = {
  product_id: number
  product_name: string
  product_code: string
  category_name: string
  quantity_sold: number
  total_revenue: number
  gross_profit: number
  profit_margin: number
  order_count: number
  available_quantity: number
}

// Top Customer
type CustomerSale = {
  customer_id: number
  customer_name: string
  customer_phone: string
  order_count: number
  total_spent: number
  avg_order_value: number
  last_purchase_date: string
}

// Order
type Order = {
  id: number
  order_number: string
  order_date: string
  status: 'PAID' | 'PENDING' | 'CANCELLED' | 'REFUNDED'
  payment_status: string
  sub_total: number
  discount_amount: number
  total_amount: number
  paid_amount: number
  notes: string
  created_by: { full_name: string }
  items: OrderItem[]
}

type OrderItem = {
  id: number
  product_id: number
  product_name: string
  product_sku: string
  product_barcode: string
  // ... quantity, price (cần xem thêm response để bổ sung đầy đủ)
}
```

---

## 8. Bảo mật

| Hạng mục              | Phương án                                                  |
|-----------------------|------------------------------------------------------------|
| Lưu trữ JWT           | iOS Keychain / Android Keystore (qua `react-native-keychain`)|
| Truyền tải            | HTTPS bắt buộc, không cho `http://`                        |
| Token lifecycle       | Hết hạn ~24h. **Không có refresh endpoint** → app phải tự re-login bằng credential lưu sẵn (xem mục 7.4) |
| Auto-logout           | Sau 15 phút app không hoạt động (configurable)             |
| Sensitive logging     | Không log token, không log body của response chứa giá tiền |
| Screenshot prevention | (Optional) chặn screenshot trên màn hình doanh thu        |
| Biometric             | (Optional) FaceID/Fingerprint mở app                       |
| Certificate pinning   | (Optional, khuyến nghị cho production)                     |

**Nguy cơ lớn nhất:** Token hết hạn không có cơ chế refresh → cần làm việc với team backend bổ sung `POST /auth/refresh` hoặc tăng thời gian sống token cho mobile.

---

## 9. UX & UI

### 9.1 Tone & style
- Tone tối giản, trắng-xanh, focus số liệu
- Currency format: `1.234.567 ₫` (vi-VN)
- Date format: `DD/MM/YYYY HH:mm`
- Số lớn rút gọn: `1.5M`, `12.3K` cho card summary

### 9.2 Loading & error states
- **Skeleton loading** cho list (không spinner toàn màn hình)
- **Pull-to-refresh** trên mọi list/dashboard
- **Empty state** với icon + lời gợi ý "Đổi khoảng thời gian"
- **Error state** với nút Retry, hiện rõ message từ backend

### 9.3 Read-only safety
- **Không có nút Edit / Delete / Add ở bất kỳ đâu**
- Hiển thị banner nhỏ ở Settings: "App này chỉ hỗ trợ xem báo cáo. Để chỉnh sửa dữ liệu, vui lòng dùng phiên bản web."

---

## 10. Tech Stack đề xuất

| Layer              | Lựa chọn                                  |
|--------------------|-------------------------------------------|
| Framework          | React Native (Expo hoặc bare)             |
| Language           | TypeScript                                |
| Navigation         | React Navigation (BottomTabs + Stack)     |
| State (client)     | Zustand                                   |
| State (server)     | TanStack Query v5                         |
| HTTP               | Axios                                     |
| Charts             | Victory Native / react-native-chart-kit   |
| Date picker        | `react-native-date-picker`                |
| Secure storage     | `react-native-keychain`                   |
| Biometric          | `react-native-biometrics` (optional)      |
| Form               | React Hook Form (cho login)               |
| Crash reporting    | Sentry                                    |
| Analytics          | Firebase Analytics                        |

---

## 11. Cấu trúc thư mục đề xuất

```
src/
├── api/
│   ├── client.ts
│   ├── auth.ts
│   ├── orders.ts
│   ├── reports.ts
│   ├── products.ts
│   ├── ipo.ts
│   └── types.ts
├── components/
│   ├── DateRangePicker/
│   ├── KPICard/
│   ├── RevenueChart/
│   ├── PaymentPieChart/
│   ├── HourlyBarChart/
│   ├── OrderListItem/
│   ├── ProductListItem/
│   ├── CustomerListItem/
│   ├── EmptyState/
│   ├── ErrorState/
│   └── SkeletonList/
├── screens/
│   ├── Login/
│   ├── Dashboard/
│   ├── Orders/
│   │   ├── OrdersList.tsx
│   │   └── OrderDetail.tsx
│   ├── Reports/
│   │   ├── TopProducts.tsx
│   │   ├── TopCustomers.tsx
│   │   └── InternalPO.tsx
│   ├── Products/
│   └── Account/
├── stores/
│   ├── auth.ts
│   └── filter.ts
├── hooks/
│   ├── useSalesSummary.ts
│   ├── useOrders.ts
│   └── ...
├── utils/
│   ├── format.ts          # formatCurrency, formatDate
│   ├── date.ts            # presets
│   └── secure-storage.ts
├── navigation/
│   └── index.tsx
└── App.tsx
```

---

## 12. Các vấn đề cần làm rõ với backend

1. ~~**Refresh token:**~~ **Đã xác nhận:** không có refresh endpoint. App sẽ tự re-login (xem 7.4).
2. ~~**Endpoint chi tiết đơn hàng:**~~ **Đã xác nhận:** `GET /sales/orders/:id` hoạt động.
3. ~~**Search trong đơn hàng:**~~ **Đã xác nhận:** `/sales/orders` hỗ trợ `search`, `status`, `payment_status`.
4. **Danh sách giá trị `status` & `payment_status`:** Hiện chỉ thấy `PAID`. Cần backend cung cấp enum đầy đủ (`PENDING`, `CANCELLED`, `REFUNDED`, `CONFIRMED`...) để build filter chip.
5. **CORS / Mobile origin:** App mobile không có origin cố định, cần đảm bảo backend không chặn.
6. **Rate limit:** Xác nhận giới hạn request/phút để mobile không bị 429.
7. **Multi-branch:** Nếu user có nhiều `branch_assignments`, header `x-branch-id` phải đổi theo branch user chọn — cần test thêm.
8. **Push notification:** Backend có gửi event (đơn mới, ngưỡng doanh thu) không? Nếu có sẽ làm thêm.

---

## 13. Roadmap triển khai

### Sprint 1 (1 tuần): Foundation
- Setup project RN + TS
- API client + interceptors
- Login screen + auth flow + secure storage
- Navigation skeleton (5 tabs)

### Sprint 2 (1.5 tuần): Dashboard
- KPI cards
- Date range picker (presets + custom)
- Revenue chart
- Hourly chart
- Payment methods pie

### Sprint 3 (1 tuần): Orders
- List với infinite scroll + statistics header
- Filter date + search
- Order detail screen (gọi `/sales/orders/:id`)

### Sprint 4 (1 tuần): Reports
- Top products (sort)
- Top customers (sort)
- Internal POs

### Sprint 5 (0.5 tuần): Products + Account
- Product search list
- Account screen + logout

### Sprint 6 (1 tuần): Polish & QA
- Skeleton, empty, error states
- Pull-to-refresh
- Test trên iOS + Android
- Crash reporting

### Sprint 7 (0.5 tuần): Release
- Icon, splash
- Build release
- Submit store

**Tổng:** ~6.5 tuần (1.5 tháng) cho 1 mobile dev full-time.

---

## 14. Tóm tắt

App mobile read-only này có thể triển khai **hoàn toàn bằng các API hiện có**, không cần xây thêm backend. Phạm vi gọn — 5 tabs, ~10 screens — và tận dụng tối đa các endpoint reports đã được tối ưu sẵn ở web. Các vấn đề tiềm tàng chính là **token lifecycle** (cần refresh endpoint) và **xác nhận một vài chi tiết API** (search, order detail) trước khi vào sprint phát triển.
