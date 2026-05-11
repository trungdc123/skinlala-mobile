# UC-07 — Xem top sản phẩm bán chạy

| Field      | Value                                  |
|------------|----------------------------------------|
| **ID**     | UC-07                                  |
| **Tên**    | Xem top sản phẩm bán chạy              |
| **Actor**  | A1 Branch Manager, A2 Backend          |
| **Priority** | P1                                   |
| **Status** | Draft                                  |

## Mô tả

User vào tab **Báo cáo** → mục Top sản phẩm để xem ranking sản phẩm bán chạy theo khoảng thời gian, có thể đổi tiêu chí sort.

## Pre-conditions

- User đã đăng nhập, có `branchId`
- Có dateRange (mặc định: hôm nay)

## Main flow

1. User chọn tab **Báo cáo** → mục **Top sản phẩm**
2. App đọc dateRange + sortBy mặc định `quantity_sold`
3. App gửi `GET /reports/sales-by-product?start_date=&end_date=&branch_id=&limit=100&sort_by={sortBy}`
4. Hiển thị skeleton
5. Khi data về:
   - **Sort tab/chip**: Số lượng | Doanh thu | Lợi nhuận | Số đơn
   - **List**: mỗi item là 1 sản phẩm với rank, tên, mã, category, các số chính
6. User đổi sort → refetch với `sort_by` mới
7. User đổi date range (UC-03) → refetch
8. User tap sản phẩm → (tùy chọn) chuyển sang Product detail (chưa MVP)

## Alternative flows

### A1. Empty
- Hiện "Không có sản phẩm bán ra trong khoảng thời gian này"

### A2. Pull-to-refresh
- Refetch với key hiện tại

## Post-conditions

- List sort theo tiêu chí user chọn
- Cache 5 phút

## API liên quan

### `GET /reports/sales-by-product`

**Query:** `start_date`, `end_date`, `branch_id`, `limit` (default 100), `sort_by`

**Sort options:**
| Value             | Hiển thị      |
|-------------------|---------------|
| `quantity_sold`   | Số lượng      |
| `total_revenue`   | Doanh thu     |
| `gross_profit`    | Lợi nhuận     |
| `order_count`     | Số đơn        |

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

## UI note

```
┌────────────────────────────────┐
│ ← Top sản phẩm                 │
├────────────────────────────────┤
│ 📅 Hôm nay                     │
├────────────────────────────────┤
│ [SL] [Doanh thu] [LN] [Đơn]   │  ← sort chip
├────────────────────────────────┤
│ #1 🏆 Hồ lô nhỏ                │
│    ĂN VẶT • SP001951-28        │
│    SL: 7  •  56.000₫          │
│    Tồn: 150                    │
├────────────────────────────────┤
│ #2 Bánh quế coowy              │
│    ...                         │
└────────────────────────────────┘
```

## Acceptance Criteria

- [ ] Default sort = `quantity_sold` (Số lượng)
- [ ] Đổi sort → list re-order đúng
- [ ] Top 3 có badge khác (vàng/bạc/đồng)
- [ ] Hiển thị `available_quantity` (tồn kho hiện tại)
- [ ] Tap product không gây crash (kể cả khi chưa có Product detail screen)
- [ ] Cập nhật khi đổi date range

## Edge cases

- `total_cost = 0` → `profit_margin = 100%` hợp lý không? (sản phẩm chưa nhập giá vốn)
- Product đã xóa nhưng vẫn có doanh thu → hiển thị name từ snapshot
- `limit=100` có đủ không? Cần xem có endpoint pagination không

## References

- [system-design.md §5.4](../02-design/system-design.md)
