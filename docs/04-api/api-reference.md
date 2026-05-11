# API Reference

**Base URL:** `https://skinlala.digital-free.store/api/v1`

## Authentication

### `POST /auth/login`

Đăng nhập, trả về JWT.

**Request:**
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
    "email": "...",
    "role": { "name": "branch_manager", "display_name": "Branch Manager", "level": 3 },
    "branch_assignments": [
      {
        "branch_id": 28,
        "branch": { "id": 28, "name": "TAM KỲ", "code": "TK001", "address": "..." }
      }
    ]
  }
}
```

**Token lifetime:** ~24h. Decode để đọc `exp` (Unix seconds).

---

## Common Headers

Mọi endpoint dưới đây (trừ `/auth/login`) **bắt buộc**:

```
Authorization: Bearer <JWT>
Content-Type: application/json
x-branch-id: <branch_id>
```

---

## Sales Orders

### `GET /sales/orders`

Danh sách đơn hàng.

**Query params:**
| Param            | Type    | Required | Note                                          |
|------------------|---------|----------|-----------------------------------------------|
| `branch_id`      | number  | yes      |                                               |
| `start_date`     | string  | yes      | `YYYY-MM-DD`                                  |
| `end_date`       | string  | yes      | `YYYY-MM-DD`                                  |
| `page`           | number  | no       | default 1                                     |
| `limit`          | number  | no       | default 20                                    |
| `search`         | string  | no       | search theo `order_number`                    |
| `status`         | string  | no       | `PAID`, ... (chưa xác nhận hết enum)          |
| `payment_status` | string  | no       |                                               |

**Response:**
```json
{
  "data": {
    "orders": [ /* Order[] */ ],
    "pagination": { "limit": 20, "page": 1, "total": 2541 },
    "statistics": {
      "total_orders": 2541,
      "total_completed_orders": 2538,
      "total_refunded_orders": 4,
      "total_revenue": 219438012,
      "avg_order_value": 86460.99
    }
  },
  "message": "Sales orders retrieved successfully"
}
```

### `GET /sales/orders/:id`

Chi tiết đơn hàng.

**Response:**
```json
{ "data": { /* Order với items, customer, totals đầy đủ */ } }
```

**Order schema (rút gọn):**
```ts
{
  id: number
  order_number: string
  branch: Branch
  order_date: string  // ISO
  status: 'PAID' | string
  payment_status: 'PAID' | string
  sub_total: number
  discount_amount: number
  product_discount_amount: number
  cart_discount_amount: number
  tax_amount: number
  total_amount: number
  paid_amount: number
  cash_received: number
  change_amount: number
  loyalty_points_earned: number
  loyalty_points_used: number
  applied_promotions: string  // JSON string
  coupon_code: string
  notes: string
  internal_notes: string
  created_by: User
  items: OrderItem[]
}

OrderItem {
  id: number
  product_id: number
  product_name: string
  product_sku: string
  product_barcode: string
  unit: { id: number; name: string; abbreviation: string }
  // quantity, price chưa thấy rõ trong response — cần xác nhận
}
```

---

## Reports

### `GET /reports/sales-summary`

Tổng hợp doanh thu theo period.

**Query:** `start_date`, `end_date`, `branch_id`, `group_by` (`daily` / `weekly` / `monthly`)

**Response:**
```json
{
  "report": [
    {
      "period": "2026-04-26T00:00:00+07:00",
      "branch_id": 28,
      "branch_name": "TAM KỲ",
      "total_orders": 102,
      "completed_orders": 102,
      "cancelled_orders": 0,
      "refunded_orders": 1,
      "gross_sales": 9252000,
      "net_sales": 9252000,
      "total_discounts": 0,
      "final_revenue": 9252000,
      "total_refunds": 99000,
      "unique_customers": 25,
      "average_order_value": 90705.88
    }
  ]
}
```

### `GET /reports/payment-methods`

Phân bổ doanh thu theo phương thức thanh toán.

**Query:** `start_date`, `end_date`, `branch_id`

**Response:**
```json
{
  "report": [
    { "payment_method": "Cash", "total_sales": 129148510, "order_count": 1628, "percentage": 58.83 },
    { "payment_method": "Bank Transfer", "total_sales": 90388502, "order_count": 915, "percentage": 41.17 }
  ]
}
```

### `GET /reports/hourly-trends`

Doanh thu theo giờ trong ngày.

**Query:** `start_date`, `end_date`, `branch_id`

**Response:**
```json
{
  "report": [
    {
      "hour": 8,
      "total_order_count": 9,
      "total_revenue": 909000,
      "total_items_sold": 9,
      "total_customers": 0,
      "avg_revenue": 909000,
      "avg_orders_per_hour": 9
    }
  ]
}
```

### `GET /reports/sales-by-product`

Top sản phẩm bán chạy.

**Query:** `start_date`, `end_date`, `branch_id`, `limit` (default 100), `sort_by`

**Sort options:** `quantity_sold`, `total_revenue`, `gross_profit`, `order_count`

**Response:**
```json
{
  "report": [
    {
      "product_id": 207169,
      "product_name": "Hồ lô nhỏ",
      "product_code": "SP001951-28",
      "category_name": "ĂN VẶT",
      "quantity_sold": 7,
      "total_revenue": 56000,
      "total_cost": 0,
      "gross_profit": 56000,
      "profit_margin": 100,
      "order_count": 6,
      "avg_quantity_per_order": 1.17,
      "available_quantity": 150
    }
  ]
}
```

### `GET /reports/sales-by-customer`

Top khách hàng.

**Query:** `start_date`, `end_date`, `branch_id`, `limit` (default 50), `sort_by`

**Sort options:** `total_spent`, `order_count`, `avg_order_value`, `items_purchased`

**Response:**
```json
{
  "report": [
    {
      "customer_id": 4287,
      "customer_name": "gấm",
      "customer_phone": "0354439643",
      "order_count": 18,
      "total_spent": 26766000,
      "items_purchased": 19,
      "avg_order_value": 1487000,
      "points_earned": 0,
      "points_used": 0,
      "last_purchase_date": "2026-04-25T00:00:00+07:00"
    }
  ]
}
```

---

## Internal Purchase Orders

### `GET /internal-purchase-orders`

Đơn nhập hàng nội bộ (chuyển kho).

**Query:** `page`, `limit`

**Response:**
```json
{
  "limit": 20,
  "orders": [
    {
      "id": 2115,
      "order_number": "IPO-20260425-93946",
      "source_branch": { "id": 1, "name": "Headquarters" },
      "dest_branch": { "id": 28, "name": "TAM KỲ" },
      "status": "PENDING",
      "total_amount": 2560000,
      "paid_amount": 0,
      "debt_amount": 0,
      "created_by": { "full_name": "System Administrator" }
    }
  ]
}
```

---

## Products

### `GET /products`

Danh sách sản phẩm (có search).

**Query:** `page`, `per_page`, `search`

**Response:**
```json
{
  "products": [
    {
      "id": 325271,
      "name": "Xịt khoáng lô hội Arumore",
      "sku": "BA135",
      "barcode": "BA135",
      "price": 98000,
      "cost": 0,
      "category": { "id": 231, "name": "Mỹ Phẩm" },
      "supplier": { "id": 24, "name": "MỸ PHẨM DT" },
      "base_unit": { "id": 56, "name": "Cái" },
      "is_active": true
    }
  ]
}
```

---

## Common error codes

| HTTP | Khi nào                                              |
|------|------------------------------------------------------|
| 400  | Sai param (date format, missing required)            |
| 401  | Token sai/hết hạn → trigger UC-13                    |
| 403  | Không có quyền (vd: query branch khác)               |
| 404  | Resource không tồn tại                               |
| 429  | Rate limit (chưa xác nhận có không)                  |
| 5xx  | Server error                                         |

---

## Cần làm rõ với backend

1. ❓ Refresh token endpoint — **đã xác nhận: không có** (xử lý bằng UC-13)
2. ❓ Danh sách đầy đủ giá trị enum cho `status`, `payment_status`
3. ❓ `OrderItem` có trường `quantity`, `price`, `subtotal` không? (response mẫu chưa thấy rõ)
4. ❓ `/internal-purchase-orders` và `/products` có trả `pagination.total` không?
5. ❓ `/internal-purchase-orders` có tự lọc theo `x-branch-id` không, hay phải truyền param?
6. ❓ Rate limit (request/phút) là bao nhiêu?
7. ❓ CORS / origin check khi gọi từ mobile

## Tham chiếu

- [api-curl-samples.md](./api-curl-samples.md) — Curl mẫu raw từ DevTools
- [system-design.md](../02-design/system-design.md) — Cách dùng API trong app
