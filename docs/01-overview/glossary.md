# Glossary — Thuật ngữ & Viết tắt

## Bussiness terms

| Thuật ngữ              | Giải thích                                                        |
|------------------------|-------------------------------------------------------------------|
| **Branch**             | Chi nhánh / cửa hàng (vd: `TAM KỲ`, code `TK001`, id `28`)         |
| **Branch Manager**     | Người quản lý 1 chi nhánh, có quyền xem mọi báo cáo của chi nhánh đó |
| **Order**              | Đơn hàng bán cho khách (POS Order)                                |
| **Internal PO (IPO)**  | Đơn nhập hàng nội bộ — chi nhánh A chuyển hàng cho chi nhánh B    |
| **AOV**                | Average Order Value — giá trị đơn trung bình                      |
| **Gross sales**        | Doanh thu gộp (chưa trừ giảm giá)                                 |
| **Net sales**          | Doanh thu thuần                                                   |
| **Final revenue**      | Doanh thu cuối cùng                                               |
| **Refund**             | Hoàn trả hàng / hoàn tiền                                         |
| **Loyalty points**     | Điểm tích lũy của khách hàng                                      |

## Technical terms

| Viết tắt / Term    | Giải thích                                                       |
|--------------------|------------------------------------------------------------------|
| **JWT**            | JSON Web Token — token đăng nhập trả về sau `/auth/login`        |
| **`exp`**          | Trường `exp` trong JWT — thời điểm token hết hạn (epoch seconds) |
| **`x-branch-id`**  | Header bắt buộc cho mọi request reports/orders                   |
| **MVP**            | Minimum Viable Product — phiên bản tối thiểu khả dụng            |
| **UC**             | Use Case                                                         |
| **IA**             | Information Architecture — cấu trúc thông tin                    |
| **KPI**            | Key Performance Indicator                                        |
| **Secure Storage** | Keychain (iOS) / Keystore (Android) — lưu data nhạy cảm          |
| **TanStack Query** | Thư viện quản lý server state (cache, retry, refetch)            |
| **Zustand**        | Thư viện quản lý state client                                    |

## Status / enum tham chiếu

### Order status
| Giá trị         | Ý nghĩa                          | Đã thấy trong data |
|-----------------|----------------------------------|---------------------|
| `PAID`          | Đã thanh toán, hoàn thành        | Có                  |
| `PENDING`       | Chờ xử lý                        | Cần xác nhận        |
| `CANCELLED`     | Đã hủy                           | Cần xác nhận        |
| `REFUNDED`      | Đã hoàn tiền                     | Cần xác nhận        |
| `CONFIRMED`     | Đã xác nhận (chưa thanh toán?)   | Cần xác nhận        |

### Payment status
| Giá trị    | Ý nghĩa                   |
|------------|---------------------------|
| `PAID`     | Đã thanh toán đầy đủ      |
| (khác)     | Cần xác nhận với backend  |

### Internal PO status
| Giá trị      | Ý nghĩa            |
|--------------|--------------------|
| `PENDING`    | Chờ xử lý          |
| `COMPLETED`  | Hoàn thành         |
| (khác)       | Cần xác nhận       |
