# UC-03 — Filter theo khoảng thời gian

| Field      | Value                                  |
|------------|----------------------------------------|
| **ID**     | UC-03                                  |
| **Tên**    | Filter theo khoảng thời gian           |
| **Actor**  | A1 Branch Manager                      |
| **Priority** | P0                                   |
| **Status** | Draft                                  |

## Mô tả

User chọn khoảng thời gian để lọc data hiển thị trên Dashboard, Order list, các báo cáo. Filter có **preset nhanh** + **chọn tùy chỉnh**.

## Pre-conditions

- User đang ở 1 trong các màn: Dashboard, Orders, Top Products, Top Customers
- Có FilterStore (Zustand) lưu state hiện tại

## Main flow

1. User bấm nút filter ngày ở header (hiện text "Hôm nay" / "7 ngày" / etc.)
2. App mở **Date Range Picker** (bottom sheet)
3. Bottom sheet hiển thị:
   - **Preset chips**: Hôm nay, Hôm qua, 7 ngày qua, 30 ngày qua, Tháng này, Tháng trước, Tùy chỉnh
   - **Custom calendar** (chỉ hiện khi chọn "Tùy chỉnh")
4. User chọn 1 preset hoặc chọn `from`/`to` ở calendar
5. User bấm **Áp dụng**
6. App update FilterStore: `{ dateRange: { from, to }, preset }`
7. App đóng bottom sheet
8. Mọi component đang subscribe FilterStore tự refetch với dateRange mới (TanStack Query invalidate query có key chứa dateRange)

## Alternative flows

### A1. Custom range
- Bước 4: User chọn "Tùy chỉnh" → calendar hiện
- User chọn `from`, sau đó chọn `to`
- Validate: `from <= to`, `to <= today`, range không quá 1 năm
- Nếu invalid → disable nút Áp dụng + hiện inline message

### A2. User huỷ
- Bấm icon X hoặc tap ngoài bottom sheet → đóng, không thay đổi state

### A3. Reset về mặc định
- Có nút "Đặt lại" → set về `Hôm nay`

## Post-conditions

- FilterStore cập nhật dateRange + preset
- Các màn đang mở refetch data mới

## Implementation note

```ts
// Preset → range
const presets = {
  today: () => ({ from: today, to: today }),
  yesterday: () => ({ from: yesterday, to: yesterday }),
  '7d': () => ({ from: today.minus({ days: 6 }), to: today }),
  '30d': () => ({ from: today.minus({ days: 29 }), to: today }),
  thisMonth: () => ({ from: today.startOf('month'), to: today }),
  lastMonth: () => ({
    from: today.minus({ months: 1 }).startOf('month'),
    to: today.minus({ months: 1 }).endOf('month'),
  }),
}
```

API format: `YYYY-MM-DD` (timezone Asia/Ho_Chi_Minh).

## UI note

```
┌────────────────────────────────┐
│  Chọn khoảng thời gian       ✕ │
├────────────────────────────────┤
│  [Hôm nay] [Hôm qua] [7 ngày] │
│  [30 ngày] [Tháng này]         │
│  [Tháng trước] [Tùy chỉnh]     │
├────────────────────────────────┤
│  📅 Từ: 26/04/2026             │
│  📅 Đến: 26/04/2026            │
├────────────────────────────────┤
│       [Đặt lại]  [Áp dụng]     │
└────────────────────────────────┘
```

## Acceptance Criteria

- [ ] 7 preset chips hoạt động đúng (test mỗi preset → data thay đổi)
- [ ] Tùy chỉnh: chọn được `from`, `to` qua calendar
- [ ] Validate `from <= to`
- [ ] Áp dụng → tất cả màn đang mở refetch
- [ ] Hủy bỏ → state không đổi
- [ ] Date format hiển thị `DD/MM/YYYY`
- [ ] Múi giờ Asia/Ho_Chi_Minh, không lệch ngày khi qua nửa đêm

## Edge cases

- Chọn ngày tương lai → disable hoặc hiện cảnh báo
- Range > 1 năm → cảnh báo "Khoảng thời gian quá dài, kết quả có thể tải chậm"
- Đổi múi giờ thiết bị → nên dùng timezone fixed `Asia/Ho_Chi_Minh` cho đồng bộ với backend

## References

- [system-design.md §5.2](../02-design/system-design.md)
- Áp dụng cho: UC-02, UC-04, UC-07, UC-08
