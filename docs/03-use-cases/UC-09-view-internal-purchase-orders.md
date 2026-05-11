# UC-09 — Xem đơn nhập hàng nội bộ

| Field      | Value                                  |
|------------|----------------------------------------|
| **ID**     | UC-09                                  |
| **Tên**    | Xem đơn nhập hàng nội bộ (chuyển kho)  |
| **Actor**  | A1 Branch Manager, A2 Backend          |
| **Priority** | P2                                   |
| **Status** | Draft                                  |

## Mô tả

User xem các Internal Purchase Order (IPO) — đơn chuyển hàng giữa các chi nhánh / kho. Giúp branch manager nắm tình hình hàng đang về chi nhánh mình.

## Pre-conditions

- User đã đăng nhập, có `branchId`

## Main flow

1. User chọn tab **Báo cáo** → mục **Đơn nhập hàng**
2. App gửi `GET /internal-purchase-orders?page=1&limit=20`
3. Hiển thị skeleton
4. Khi data về: list IPO với:
   - `order_number` (vd `IPO-20260425-93946`)
   - Source → Dest: `source_branch.name` → `dest_branch.name`
   - `status` badge (PENDING / COMPLETED / ...)
   - `total_amount`, `paid_amount`, `debt_amount`
   - Created by, ngày tạo
5. Infinite scroll khi scroll xuống

## Alternative flows

### A1. Filter theo trạng thái (P2)
- Filter chips: All / Pending / Completed (chưa MVP)

### A2. Empty
- "Không có đơn nhập hàng nào"

### A3. Tap 1 IPO → xem chi tiết (chưa MVP, P2)

## API liên quan

### `GET /internal-purchase-orders`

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
      "source_warehouse": { "id": 55, "name": "KHẨU TRANG" },
      "dest_warehouse": { "id": 27, "name": "TAM KỲ" },
      "status": "PENDING",
      "total_amount": 2560000,
      "paid_amount": 0,
      "debt_amount": 0,
      "total_returned_amount": 0,
      "notes": "",
      "created_by": { "username": "admin", "full_name": "System Administrator" }
    }
  ]
}
```

> ⚠️ Response không có `pagination.total` rõ ràng — chỉ có `limit`. Cần xác nhận với backend cách biết tổng số trang.

## UI note

```
┌────────────────────────────────┐
│ ← Đơn nhập hàng                │
├────────────────────────────────┤
│ #IPO-20260425-93946            │
│ Headquarters → TAM KỲ          │
│ 🟡 PENDING                     │
│ 2.560.000₫                     │
│ Tạo: System Administrator      │
├────────────────────────────────┤
│ ...                            │
└────────────────────────────────┘
```

## Acceptance Criteria

- [ ] Hiển thị danh sách IPO của branch hiện tại
- [ ] Status badge có màu phân biệt
- [ ] Source/dest hiển thị rõ
- [ ] Infinite scroll hoạt động (hoặc dừng khi response trả < `limit` items)
- [ ] Format tiền

## Edge cases

- Backend filter theo `dest_branch_id = branchId`? Cần xác nhận. Nếu không filter, app phải tự lọc client.
- IPO rất nhiều → cần lazy load
- Status có thể có giá trị khác `PENDING`/`COMPLETED` — chuẩn bị fallback

## References

- [system-design.md §5.6](../02-design/system-design.md)
