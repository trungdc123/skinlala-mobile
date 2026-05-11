# Skinlala Sales Mobile App — Documentation

Tài liệu thiết kế cho mobile app **read-only** của hệ thống quản lý bán hàng Skinlala.

## Cấu trúc tài liệu

```
docs/
├── README.md                        ← bạn đang đọc (index)
│
├── 01-overview/                     ← Bức tranh tổng thể
│   ├── product-overview.md          ← Mục tiêu, phạm vi, người dùng
│   └── glossary.md                  ← Thuật ngữ, viết tắt
│
├── 02-design/                       ← Thiết kế hệ thống
│   └── system-design.md             ← Kiến trúc, tech stack, data flow
│
├── 03-use-cases/                    ← Use Case Detail (chi tiết hành vi)
│   ├── README.md                    ← Index tất cả use case + actor
│   ├── UC-01-login.md
│   ├── UC-02-view-dashboard.md
│   ├── UC-03-filter-by-date.md
│   ├── UC-04-view-order-list.md
│   ├── UC-05-search-order.md
│   ├── UC-06-view-order-detail.md
│   ├── UC-07-view-top-products.md
│   ├── UC-08-view-top-customers.md
│   ├── UC-09-view-internal-purchase-orders.md
│   ├── UC-10-search-product.md
│   ├── UC-11-view-account.md
│   ├── UC-12-logout.md
│   └── UC-13-auto-relogin.md
│
├── 04-api/                          ← Tài liệu API
│   ├── api-curl-samples.md          ← Curl mẫu (raw từ DevTools)
│   └── api-reference.md             ← (sẽ bổ sung) endpoint, schema, query
│
└── 05-planning/                     ← Kế hoạch triển khai
    └── workplan.md                  ← Roadmap, timeline, sprint
```

## Đọc tài liệu theo thứ tự

| Bạn là...                        | Đọc theo thứ tự                                                       |
|----------------------------------|-----------------------------------------------------------------------|
| **Stakeholder / chủ doanh nghiệp** | `01-overview/product-overview.md` → `05-planning/workplan.md`        |
| **PM / BA**                      | `01-overview/` → `03-use-cases/` → `05-planning/`                     |
| **Developer (mobile)**           | `02-design/system-design.md` → `03-use-cases/` → `04-api/`            |
| **Developer (backend)**          | `04-api/` → `02-design/system-design.md` (mục 12 — vấn đề cần làm rõ) |
| **QA / Tester**                  | `03-use-cases/` (mỗi UC có acceptance criteria + test scenarios)      |

## Quy ước

- **Use Case ID**: `UC-XX-<slug>` — không bao giờ đổi số sau khi đã đặt
- **Tham chiếu chéo**: dùng markdown link, ví dụ `[UC-01](./03-use-cases/UC-01-login.md)`
- **Ngày**: ISO `YYYY-MM-DD`
- **Status của UC**: `Draft` / `Reviewed` / `Approved` / `Implemented`
- **Mọi thay đổi lớn**: cập nhật mục "Changelog" trong từng file (nếu có)

## Liên hệ

- **Owner:** TBD
- **Backend contact:** TBD
- **Last update:** 2026-04-26
