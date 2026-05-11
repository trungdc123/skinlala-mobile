# UC-04 — Xem danh sách đơn hàng

| Field      | Value                                  |
|------------|----------------------------------------|
| **ID**     | UC-04                                  |
| **Tên**    | Xem danh sách đơn hàng                 |
| **Actor**  | A1 Branch Manager, A2 Backend          |
| **Priority** | P0                                   |
| **Status** | Draft                                  |

## Mô tả

User vào tab Đơn hàng để xem danh sách các đơn của chi nhánh trong khoảng thời gian đã chọn. Có tóm tắt thống kê ở header và infinite scroll cho phần list.

## Pre-conditions

- User đã đăng nhập, có `branchId`
- Có dateRange trong FilterStore (mặc định: hôm nay)

## Main flow

1. User vào tab **Đơn hàng**
2. App đọc `dateRange` từ FilterStore
3. App gửi `GET /sales/orders?branch_id={X}&start_date={from}&end_date={to}&page=1&limit=20`
4. Hiển thị skeleton loading
5. Khi data về:
   - **Header summary** (lấy từ `data.statistics`):
     - Tổng đơn: `total_orders`
     - Doanh thu: `total_revenue`
     - Hoàn thành: `total_completed_orders`
     - Hoàn trả: `total_refunded_orders`
     - AOV: `avg_order_value`
   - **List** (lấy từ `data.orders[]`): mỗi item hiện `order_number`, `order_date`, `total_amount`, badge `status`, `created_by.full_name`
6. User scroll xuống dưới → khi gần cuối list, app gọi page tiếp theo (`page=2`, `page=3`, ...)
7. Dừng load thêm khi `page * limit >= pagination.total`

## Alternative flows

### A1. Empty
- Bước 5: `data.orders` rỗng
- Hiện empty state: "Không có đơn hàng trong khoảng thời gian này. Thử đổi bộ lọc."

### A2. Pull-to-refresh
- User kéo xuống → reset về `page=1`, refetch

### A3. Đổi date range
- User mở UC-03, chọn range khác → refetch từ page 1

### A4. Tap vào 1 đơn
- Chuyển sang UC-06 (Xem chi tiết đơn hàng)

### A5. Search
- Xem UC-05

### A6. Lỗi mạng
- Hiện error state với nút "Thử lại"
- Nếu đã có data từ cache → vẫn hiển thị, banner mỏng "Không cập nhật được"

## Post-conditions

- List hiển thị đúng đơn hàng theo filter
- Cache TanStack Query: staleTime 30s

## API liên quan

### `GET /sales/orders`

**Query params:**
- `branch_id` (number, required)
- `start_date`, `end_date` (`YYYY-MM-DD`)
- `page`, `limit` (default 20)
- `search` (optional, xem UC-05)

**Response:**
```json
{
  "data": {
    "orders": [
      {
        "id": 152526,
        "order_number": "20260426-6448",
        "order_date": "2026-04-26T22:00:57+07:00",
        "status": "PAID",
        "payment_status": "PAID",
        "total_amount": 527000,
        "paid_amount": 527000,
        "created_by": { "full_name": "Nhân viên bán hàng Tam Kỳ" },
        "items": [ ... ]
      }
    ],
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

## UI note

```
┌────────────────────────────────┐
│ ← Đơn hàng                     │
├────────────────────────────────┤
│ 📅 Hôm nay         🔍 [Search] │
├────────────────────────────────┤
│ 📊  102 đơn  •  9.2M ₫         │  ← header summary
│     AOV 90.7K ₫                │
├────────────────────────────────┤
│ #20260426-6448      527.000 ₫ │
│ 22:00 • PAID                  │
│ NV: Nhân viên bán hàng TK     │
├────────────────────────────────┤
│ #20260426-6447      230.000 ₫ │
│ 21:50 • PAID                  │
├────────────────────────────────┤
│   ... (infinite scroll)       │
└────────────────────────────────┘
```

## Acceptance Criteria

- [ ] Hiển thị đúng số đơn theo filter ngày
- [ ] Header summary khớp với `data.statistics`
- [ ] Infinite scroll: load thêm trang khi cách cuối ~5 item
- [ ] Pull-to-refresh hoạt động, reset về page 1
- [ ] Loading state có skeleton, không spinner toàn màn
- [ ] Tap order → mở chi tiết (UC-06)
- [ ] Empty state khi không có data
- [ ] Format tiền `1.234.567 ₫`, format giờ `HH:mm`
- [ ] Status badge có màu phân biệt (PAID xanh, CANCELLED đỏ, ...)

## Edge cases

- `pagination.total` = 0 nhưng `statistics.total_orders` > 0 → bug backend, log warning
- Data quá nhiều cho 1 ngày (>1000 đơn) → đảm bảo FlatList virtualized
- Tap đơn nhưng mạng lỗi khi mở detail → quay lại list, toast error

## References

- [system-design.md §5.3](../02-design/system-design.md)
- [UC-05 Search](./UC-05-search-order.md)
- [UC-06 Detail](./UC-06-view-order-detail.md)
