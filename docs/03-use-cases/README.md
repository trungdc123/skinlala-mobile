# Use Cases — Index

## Actors

| ID    | Actor                  | Mô tả                                                  |
|-------|------------------------|--------------------------------------------------------|
| A1    | **Branch Manager**     | User đăng nhập app, quản lý báo cáo chi nhánh mình     |
| A2    | **Backend System**     | API server xác thực và trả dữ liệu                     |
| A3    | **Mobile OS**          | iOS/Android — Secure Storage, biometric, lifecycle     |

## Danh sách Use Case

| ID   | Tên                                  | Actor       | Priority | Status |
|------|--------------------------------------|-------------|----------|--------|
| [UC-01](./UC-01-login.md) | Đăng nhập                | A1, A2     | P0       | Draft  |
| [UC-02](./UC-02-view-dashboard.md) | Xem dashboard tổng quan | A1, A2 | P0       | Draft  |
| [UC-03](./UC-03-filter-by-date.md) | Filter theo khoảng thời gian | A1 | P0    | Draft  |
| [UC-04](./UC-04-view-order-list.md) | Xem danh sách đơn hàng  | A1, A2     | P0       | Draft  |
| [UC-05](./UC-05-search-order.md) | Tìm kiếm đơn hàng         | A1, A2     | P1       | Draft  |
| [UC-06](./UC-06-view-order-detail.md) | Xem chi tiết đơn hàng| A1, A2     | P0       | Draft  |
| [UC-07](./UC-07-view-top-products.md) | Xem top sản phẩm bán chạy | A1, A2 | P1     | Draft  |
| [UC-08](./UC-08-view-top-customers.md) | Xem top khách hàng  | A1, A2     | P1       | Draft  |
| [UC-09](./UC-09-view-internal-purchase-orders.md) | Xem đơn nhập hàng | A1, A2 | P2 | Draft |
| [UC-10](./UC-10-search-product.md) | Tra cứu sản phẩm         | A1, A2     | P2       | Draft  |
| [UC-11](./UC-11-view-account.md) | Xem hồ sơ tài khoản        | A1         | P1       | Draft  |
| [UC-12](./UC-12-logout.md) | Đăng xuất                        | A1         | P1       | Draft  |
| [UC-13](./UC-13-auto-relogin.md) | Tự động re-login (token gần hết hạn) | A1, A2, A3 | P0 | Draft |

**Priority:**
- P0 — Bắt buộc cho MVP
- P1 — Cần có nhưng có thể sau MVP
- P2 — Có thì tốt

## Sơ đồ quan hệ Use Case

```
┌─────────────────────────────────────────────────────┐
│                                                     │
│   UC-01 Login ─────────────► (vào app)              │
│        │                                            │
│        │      ┌────────── UC-13 Auto Re-login       │
│        │      │            (chạy ngầm)              │
│        ▼      ▼                                     │
│   ┌─────────────────────────────────────────┐       │
│   │  Main Tabs                              │       │
│   │                                         │       │
│   │  Tab Dashboard: UC-02 + UC-03           │       │
│   │  Tab Orders:    UC-04 → UC-05, UC-06    │       │
│   │  Tab Reports:   UC-07, UC-08, UC-09     │       │
│   │  Tab Products:  UC-10                   │       │
│   │  Tab Account:   UC-11 → UC-12           │       │
│   └─────────────────────────────────────────┘       │
│                                                     │
└─────────────────────────────────────────────────────┘
```

## Template Use Case

Mỗi UC follow cấu trúc:

1. **Metadata:** ID, Tên, Actor, Priority, Status
2. **Mô tả ngắn**
3. **Pre-conditions**
4. **Main flow** (happy path, đánh số)
5. **Alternative flows** (rẽ nhánh)
6. **Post-conditions**
7. **API liên quan** (endpoint, request, response)
8. **UI / Wireframe note**
9. **Acceptance Criteria** (checklist QA)
10. **Edge cases / lỗi**
11. **References**
