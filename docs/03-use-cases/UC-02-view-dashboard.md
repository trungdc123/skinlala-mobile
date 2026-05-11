# UC-02 — Xem Dashboard tổng quan

| Field      | Value                                  |
|------------|----------------------------------------|
| **ID**     | UC-02                                  |
| **Tên**    | Xem Dashboard tổng quan                |
| **Actor**  | A1 Branch Manager, A2 Backend          |
| **Priority** | P0                                   |
| **Status** | Draft                                  |

## Mô tả

Sau khi đăng nhập, user thấy màn Dashboard hiển thị các chỉ số tổng hợp về doanh thu, đơn hàng, biểu đồ theo thời gian và phương thức thanh toán của chi nhánh mình. Mặc định khoảng thời gian là **Hôm nay**.

## Pre-conditions

- User đã đăng nhập (UC-01)
- Có `branchId` trong store
- Token còn hạn

## Main flow

1. User vào tab **Dashboard**
2. App đọc `dateRange = { from: today, to: today }` từ FilterStore
3. App gửi đồng thời 3 request:
   - `GET /reports/sales-summary?start_date={from}&end_date={to}&branch_id={branchId}&group_by=daily`
   - `GET /reports/payment-methods?start_date={from}&end_date={to}&branch_id={branchId}`
   - `GET /reports/hourly-trends?start_date={from}&end_date={to}&branch_id={branchId}` *(chỉ khi `from === to`)*
4. Hiển thị skeleton loading khi đang chờ
5. Khi data về:
   - **KPI Cards** (top): Tổng doanh thu, Tổng đơn, AOV, Số khách hàng
   - **Revenue chart**: line chart, mỗi điểm 1 ngày (chỉ hiện khi range > 1 ngày)
   - **Hourly chart**: bar chart, trục X = giờ 0–23, trục Y = doanh thu (chỉ khi 1 ngày)
   - **Payment pie**: tỉ lệ Cash / Bank Transfer
6. User có thể:
   - Pull-to-refresh để tải lại
   - Bấm vào filter bar để mở Date Range Picker (UC-03)

## Alternative flows

### A1. Khoảng thời gian > 1 ngày
- Bước 3: bỏ qua `hourly-trends`
- Bước 5: ẩn Hourly chart, hiển thị Revenue chart theo ngày

### A2. So sánh kỳ trước (optional, P1)
- Bước 3 thêm 1 request với `start_date`/`end_date` của kỳ trước (cùng độ dài)
- Hiển thị `% tăng/giảm` trên KPI cards

### A3. Không có dữ liệu
- 5a. `report` rỗng
- Hiển thị empty state: "Không có dữ liệu trong khoảng thời gian này"

### A4. Lỗi 1 trong 3 API
- 5b. App vẫn hiển thị các phần thành công, phần lỗi hiện inline error + nút retry riêng
- Không làm crash toàn màn hình

### A5. Token hết hạn
- 5c. Trigger UC-13 (auto re-login), retry request

## Post-conditions

- Dashboard hiển thị đầy đủ KPI + chart
- Cache TanStack Query: 5 phút staleTime

## API liên quan

### `GET /reports/sales-summary`
Query: `start_date`, `end_date`, `branch_id`, `group_by` (`daily` / `weekly` / `monthly`)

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
**Response:**
```json
{
  "report": [
    { "hour": 8, "total_order_count": 9, "total_revenue": 909000, "total_items_sold": 9, "total_customers": 0 }
  ]
}
```

## Cách tính KPI từ response

Khi `report[]` có nhiều phần tử (range > 1 ngày), aggregate ở client:

| KPI                    | Cách tính                                                      |
|------------------------|----------------------------------------------------------------|
| Tổng doanh thu         | `SUM(final_revenue)`                                           |
| Tổng đơn               | `SUM(total_orders)`                                            |
| Đơn hoàn thành         | `SUM(completed_orders)`                                        |
| Đơn hoàn trả           | `SUM(refunded_orders)`                                         |
| AOV                    | `SUM(final_revenue) / SUM(completed_orders)`                   |
| Khách hàng (xấp xỉ)    | `SUM(unique_customers)` *(lưu ý: có thể trùng giữa các ngày)*  |

## UI note

```
┌────────────────────────────────┐
│ ☰  Dashboard            🔔 👤  │
├────────────────────────────────┤
│  📅 [Hôm nay ▼]                │  ← Date filter (UC-03)
├────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐    │
│  │ 9.2M ₫   │  │ 102 đơn  │    │
│  │ Doanh thu│  │ Đơn hàng │    │
│  └──────────┘  └──────────┘    │
│  ┌──────────┐  ┌──────────┐    │
│  │ 90.7K ₫  │  │ 25       │    │
│  │ AOV      │  │ Khách    │    │
│  └──────────┘  └──────────┘    │
├────────────────────────────────┤
│  Doanh thu theo giờ            │
│  ▁▂▃▅█▇▅▃▂▁▂▃                  │
├────────────────────────────────┤
│  Phương thức thanh toán        │
│   ◔ Cash 58.8%                 │
│   ◔ Bank Transfer 41.2%        │
└────────────────────────────────┘
```

## Acceptance Criteria

- [ ] Mặc định hiển thị data hôm nay
- [ ] 4 KPI cards hiện đúng số (so với data backend)
- [ ] Khi 1 ngày → hiện Hourly chart, không hiện Revenue chart
- [ ] Khi >1 ngày → hiện Revenue chart, không hiện Hourly chart
- [ ] Pull-to-refresh hoạt động
- [ ] Cache 5 phút (mở lại tab trong 5 phút không gọi API)
- [ ] Empty state khi không có data
- [ ] Lỗi 1 API không kéo cả màn xuống
- [ ] Currency format `1.234.567 ₫`

## Edge cases

- Range cực dài (cả năm) → response lớn, cần test performance render chart
- `unique_customers` có thể bị overcount khi cộng nhiều ngày
- Múi giờ: backend trả `+07:00`, app cần xử lý tránh lệch ngày

## References

- [system-design.md §5.2](../02-design/system-design.md)
- [UC-03 Filter theo ngày](./UC-03-filter-by-date.md)
