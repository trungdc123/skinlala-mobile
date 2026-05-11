# UC-08 — Xem top khách hàng

| Field      | Value                                  |
|------------|----------------------------------------|
| **ID**     | UC-08                                  |
| **Tên**    | Xem top khách hàng                     |
| **Actor**  | A1 Branch Manager, A2 Backend          |
| **Priority** | P1                                   |
| **Status** | Draft                                  |

## Mô tả

User xem ranking khách hàng theo doanh thu / số đơn trong khoảng thời gian.

## Pre-conditions

- User đã đăng nhập, có `branchId`
- Có dateRange

## Main flow

1. User chọn tab **Báo cáo** → mục **Top khách hàng**
2. App đọc dateRange + sortBy mặc định `total_spent`
3. Gửi `GET /reports/sales-by-customer?start_date=&end_date=&branch_id=&limit=50&sort_by={sortBy}`
4. Hiển thị skeleton
5. Khi data về: list khách + sort chips
6. User đổi sort → refetch
7. User tap khách → (chưa MVP) xem chi tiết khách

## Alternative flows

### A1. Empty
- "Chưa có khách hàng phát sinh đơn trong khoảng này"

### A2. Khách lẻ (không có `customer_id`)
- API có thể không trả các đơn này. Cần kiểm tra. Nếu trả thì group lại thành dòng "Khách lẻ"

## API liên quan

### `GET /reports/sales-by-customer`

**Query:** `start_date`, `end_date`, `branch_id`, `limit` (default 50), `sort_by`

**Sort options:**
| Value              | Hiển thị        |
|--------------------|-----------------|
| `total_spent`      | Tổng chi tiêu   |
| `order_count`      | Số đơn          |
| `avg_order_value`  | AOV             |
| `items_purchased`  | SP đã mua       |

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

## UI note

```
┌────────────────────────────────┐
│ ← Top khách hàng               │
├────────────────────────────────┤
│ 📅 Tháng này                   │
├────────────────────────────────┤
│ [Chi tiêu][Đơn][AOV][SP]      │
├────────────────────────────────┤
│ #1 🏆 gấm                      │
│    📱 0354439643               │
│    💰 26.766.000₫  •  18 đơn   │
│    AOV: 1.487.000₫             │
│    Lần cuối: 25/04/2026        │
├────────────────────────────────┤
│ #2 bảo ty                      │
│    ...                         │
└────────────────────────────────┘
```

## Acceptance Criteria

- [ ] Default sort = `total_spent`
- [ ] Đổi sort → list re-order
- [ ] Hiện `last_purchase_date` định dạng `DD/MM/YYYY`
- [ ] Số điện thoại có thể tap để gọi (long-press copy)
- [ ] Top 3 badge

## Edge cases

- Customer không có `customer_phone` → ẩn dòng
- `points_earned/used` luôn = 0 hiện tại → có thể ẩn cho đến khi backend bật loyalty

## References

- [system-design.md §5.5](../02-design/system-design.md)
