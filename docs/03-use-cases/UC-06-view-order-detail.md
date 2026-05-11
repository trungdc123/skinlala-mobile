# UC-06 — Xem chi tiết đơn hàng

| Field      | Value                                  |
|------------|----------------------------------------|
| **ID**     | UC-06                                  |
| **Tên**    | Xem chi tiết đơn hàng                  |
| **Actor**  | A1 Branch Manager, A2 Backend          |
| **Priority** | P0                                   |
| **Status** | Draft                                  |

## Mô tả

User xem toàn bộ thông tin của 1 đơn hàng: thông tin chung, danh sách sản phẩm, tổng kết tiền, ghi chú.

## Pre-conditions

- User vừa tap vào 1 đơn từ list (UC-04) hoặc kết quả search (UC-05)
- Có `orderId` cần xem

## Main flow

1. App điều hướng đến screen Order Detail
2. App gửi `GET /sales/orders/{orderId}` với header auth + `x-branch-id`
3. Hiển thị skeleton trong khi load
4. Khi data về:
   - **Header**: `order_number`, `order_date`, badge status
   - **Customer**: nếu có `customer_id`/`contact_person`/`company_name` → hiện. Nếu là khách lẻ → "Khách lẻ"
   - **Items**: list từng `OrderItem` với `product_name`, `product_sku`, `quantity`, `unit.name`, đơn giá, thành tiền
   - **Tổng kết tiền**:
     - Subtotal: `sub_total`
     - Giảm giá sản phẩm: `product_discount_amount`
     - Giảm giá toàn đơn: `cart_discount_amount`
     - Tổng giảm: `discount_amount`
     - Thuế: `tax_amount`
     - Tổng tiền: `total_amount`
     - Đã thanh toán: `paid_amount`
     - Tiền nhận: `cash_received`
     - Tiền thối: `change_amount`
   - **Loyalty**: `loyalty_points_earned`, `loyalty_points_used` (nếu khác 0)
   - **Coupon**: `coupon_code`, `applied_promotions` (nếu có)
   - **Notes**: `notes`, `internal_notes`
   - **Created by**: `created_by.full_name`

## Alternative flows

### A1. Order không tồn tại / khác branch
- 2a. Backend trả `404` hoặc `403`
- App hiển thị error: "Không tìm thấy đơn hàng" + nút Back

### A2. Lỗi mạng
- Hiện error state với nút Retry
- Vẫn hiển thị thông tin tối thiểu từ list cache (nếu có) trong khi chờ

### A3. Token hết hạn
- Trigger UC-13 → retry

## Post-conditions

- Order Detail hiển thị đầy đủ
- Cache TanStack Query 5 phút (data đơn không đổi sau khi PAID)

## API liên quan

### `GET /sales/orders/{id}`

**Response:**
```json
{
  "data": {
    "id": 152526,
    "order_number": "20260426-6448",
    "branch": { "id": 28, "name": "TAM KỲ", ... },
    "order_date": "2026-04-26T22:00:57+07:00",
    "status": "PAID",
    "payment_status": "PAID",
    "sub_total": 527000,
    "discount_amount": 0,
    "product_discount_amount": 0,
    "cart_discount_amount": 0,
    "tax_amount": 0,
    "total_amount": 527000,
    "paid_amount": 527000,
    "cash_received": 0,
    "change_amount": 0,
    "loyalty_points_earned": 0,
    "loyalty_points_used": 0,
    "applied_promotions": "[]",
    "coupon_code": "",
    "notes": "POS Order - Đơn hàng 1",
    "internal_notes": "",
    "created_by": { "full_name": "Nhân viên bán hàng Tam Kỳ" },
    "items": [
      {
        "id": 615859,
        "product_id": 207169,
        "product_name": "Hồ lô nhỏ",
        "product_sku": "SP001951-28",
        "product_barcode": "SP001951-28",
        "unit": { "id": 57, "name": "cái", "abbreviation": "cái" }
      }
    ]
  }
}
```

> ⚠️ Trường `quantity` và `price` của item chưa thấy trong response mẫu — cần xác nhận với backend.

## UI note

```
┌────────────────────────────────┐
│ ← #20260426-6448               │
├────────────────────────────────┤
│ 🟢 PAID                        │
│ 26/04/2026 22:00               │
│ NV: Nhân viên bán hàng TK     │
├────────────────────────────────┤
│ Khách hàng                     │
│   Khách lẻ                     │
├────────────────────────────────┤
│ Sản phẩm (3)                   │
│ ┌────────────────────────────┐ │
│ │ Hồ lô nhỏ        x2        │ │
│ │ SP001951-28      50.000₫   │ │
│ └────────────────────────────┘ │
│ ┌────────────────────────────┐ │
│ │ Bánh quế coowy   x1        │ │
│ │ SP001755-28      27.000₫   │ │
│ └────────────────────────────┘ │
├────────────────────────────────┤
│ Tổng kết                       │
│ Subtotal              527.000₫ │
│ Giảm giá                    0₫ │
│ Thuế                        0₫ │
│ ──────────────────────────────│
│ Tổng tiền             527.000₫ │
│ Đã trả                527.000₫ │
├────────────────────────────────┤
│ Ghi chú                        │
│   POS Order - Đơn hàng 1       │
└────────────────────────────────┘
```

## Acceptance Criteria

- [ ] Hiển thị đúng tất cả trường quan trọng từ API
- [ ] Status badge có màu đúng
- [ ] Items list hiện đầy đủ (cuộn nếu nhiều)
- [ ] Tổng tiền tính đúng (kiểm tra `sub_total - discount_amount + tax_amount = total_amount`)
- [ ] **Không có nút Edit / Delete / Refund** ở bất kỳ chỗ nào
- [ ] Lỗi 404 → hiện message rõ ràng + Back
- [ ] Format tiền/ngày nhất quán với app
- [ ] Loyalty/coupon section ẩn khi rỗng

## Edge cases

- Item không có `unit.name` → hiện rỗng hoặc "—"
- `total_amount` không khớp `sub_total + tax - discount` → vẫn hiển thị nguyên số từ backend, không tính lại
- Đơn cũ có `loyalty_points_used > 0` nhưng customer null → cảnh báo nội bộ, vẫn render

## References

- [system-design.md §5.3](../02-design/system-design.md)
- [UC-04 Order List](./UC-04-view-order-list.md)
