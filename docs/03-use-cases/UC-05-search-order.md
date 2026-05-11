# UC-05 — Tìm kiếm đơn hàng

| Field      | Value                                  |
|------------|----------------------------------------|
| **ID**     | UC-05                                  |
| **Tên**    | Tìm kiếm đơn hàng                      |
| **Actor**  | A1 Branch Manager, A2 Backend          |
| **Priority** | P1                                   |
| **Status** | Draft                                  |

## Mô tả

User tìm đơn hàng theo `order_number` (mã đơn) trong tab Đơn hàng.

## Pre-conditions

- User đang ở tab Đơn hàng (UC-04)
- Có dateRange đang áp dụng

## Main flow

1. User bấm vào icon kính lúp / ô search ở header
2. App focus vào input search, mở keyboard
3. User gõ keyword (ví dụ `2026` hoặc `6448`)
4. App **debounce 400ms** → gửi `GET /sales/orders?branch_id=&start_date=&end_date=&search={keyword}&page=1&limit=20`
5. List + summary cập nhật theo kết quả search
6. User có thể tap đơn để xem chi tiết (UC-06)

## Alternative flows

### A1. Xóa keyword
- 4a. Keyword rỗng → bỏ param `search` khỏi request, quay lại list bình thường

### A2. Không kết quả
- 5a. `data.orders` rỗng + `pagination.total = 0`
- Hiện empty: "Không tìm thấy đơn hàng phù hợp với '{keyword}'"
- Có nút "Xóa từ khóa"

### A3. Search nhưng range hiện tại không chứa kết quả
- Gợi ý: hiển thị link "Tìm trong 30 ngày qua" — bấm sẽ tự đổi dateRange

## Post-conditions

- Query key trong TanStack Query có thêm `search`
- Khi user thoát search hoặc xóa keyword → quay về list gốc

## API liên quan

`GET /sales/orders` — param `search` đã được test:
- `search=2026` match đơn `20260426-6448`, `20260425-...`
- Search server-side, không cần lọc client

## UI note

```
┌────────────────────────────────┐
│ 🔍 Tìm mã đơn...           ✕  │
├────────────────────────────────┤
│ 📅 Hôm nay                     │
├────────────────────────────────┤
│ Kết quả: 12 đơn  •  892K ₫    │
├────────────────────────────────┤
│ #20260426-6448      527.000 ₫ │
│ ...                            │
└────────────────────────────────┘
```

## Acceptance Criteria

- [ ] Debounce 400ms — không gọi API mỗi keystroke
- [ ] Bấm X xóa keyword → quay lại list gốc
- [ ] Empty state khi không tìm thấy
- [ ] Search server-side (không tự lọc client)
- [ ] Vẫn áp dụng dateRange hiện tại
- [ ] Header summary cập nhật theo kết quả search

## Edge cases

- Keyword chứa ký tự đặc biệt → đảm bảo URL encode
- Keyword quá ngắn (1 ký tự) → có thể skip, đợi tới ≥2 ký tự
- Nhiều search liên tiếp → cancel request cũ (TanStack Query auto cancel khi key đổi)

## References

- [UC-04 Order List](./UC-04-view-order-list.md)
- [system-design.md §5.3](../02-design/system-design.md)
