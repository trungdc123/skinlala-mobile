# UC-10 — Tra cứu sản phẩm

| Field      | Value                                  |
|------------|----------------------------------------|
| **ID**     | UC-10                                  |
| **Tên**    | Tra cứu sản phẩm                       |
| **Actor**  | A1 Branch Manager, A2 Backend          |
| **Priority** | P2                                   |
| **Status** | Draft                                  |

## Mô tả

User tìm sản phẩm theo tên / SKU / barcode. Hữu ích khi khách hỏi giá hoặc check thông tin sản phẩm nhanh.

## Pre-conditions

- User đã đăng nhập

## Main flow

1. User vào tab **Sản phẩm**
2. Mặc định hiển thị danh sách trống + ô search ở header
3. User gõ keyword (ví dụ "mỹ")
4. Debounce 400ms → `GET /products?page=1&per_page=20&search={keyword}`
5. Hiển thị danh sách kết quả
6. Scroll xuống → load thêm trang
7. Tap 1 sản phẩm → mở Product Detail (chưa MVP, có thể chỉ hiện thông tin trong list)

## Alternative flows

### A1. Search trống
- Hiện hint state: "Nhập tên hoặc SKU để tìm sản phẩm"

### A2. Không có kết quả
- "Không tìm thấy sản phẩm phù hợp"

### A3. Hiển thị tất cả (không search)
- Bấm "Xem tất cả" → gọi không kèm `search`

## API liên quan

### `GET /products`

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
      "category": { "name": "Mỹ Phẩm" },
      "supplier": { "name": "MỸ PHẨM DT" },
      "is_active": true
    }
  ]
}
```

> ⚠️ Response chưa thấy `pagination.total` — cần xác nhận cách biết tổng số trang.

## UI note

```
┌────────────────────────────────┐
│ 🔍 Tìm sản phẩm...             │
├────────────────────────────────┤
│ Xịt khoáng lô hội Arumore      │
│ BA135 • Mỹ Phẩm                │
│ 98.000₫                        │
│ NCC: MỸ PHẨM DT       🟢 Active│
├────────────────────────────────┤
│ ...                            │
└────────────────────────────────┘
```

## Acceptance Criteria

- [ ] Debounce 400ms
- [ ] Hiển thị `name`, `sku`, `price`, `category`, `supplier`
- [ ] Badge `is_active` (xanh / xám)
- [ ] Empty state, hint state
- [ ] Infinite scroll khi có nhiều kết quả
- [ ] Format giá `1.234.567 ₫`

## Edge cases

- Search rỗng + tự động load all → không nên gọi API tải toàn bộ; yêu cầu user gõ ít nhất 1 ký tự hoặc bấm "Xem tất cả"
- Sản phẩm `is_active=false` vẫn nên hiển thị (để xem lịch sử) nhưng có badge "Ngừng kinh doanh"

## References

- [system-design.md §5.7](../02-design/system-design.md)
