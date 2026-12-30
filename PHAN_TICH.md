# Phân tích và thiết kế: kỳ nghỉ k đêm rẻ nhất

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `window_totals` | `nightly: list[int]`, `k: int` | `list[int]` độ dài `n - k + 1` chứa tổng giá từng kỳ `k` đêm | `k <= 0`: `ValueError("số đêm phải lớn hơn 0")`; `k > len(nightly)` hoặc `nightly` rỗng: `[]` |
| `cheapest_stay` | `nightly: list[int]`, `k: int` | `(ngay_nhan_phong, tong_gia)` | Bằng giá: chọn ngày sớm nhất; không đủ `k` đêm: `None`; `k <= 0`: `ValueError` |
| `stays_within` | `nightly: list[int]`, `k: int`, `budget: int` | `list[int]` các ngày nhận phòng tăng dần có tổng `<= budget` | Không ngày nào vừa hoặc `k > n`: `[]`; `k <= 0`: `ValueError` |
| `stay_report` | `nightly: list[int]`, `k: int`, `budget: int` | `list[str]` 2 dòng báo cáo | Không đủ `k` đêm: `["<k> đêm: bảng giá chỉ có <n> đêm"]`; không vừa ngân sách: dòng 2 ghi `nhận ngày không có ngày nào`; `k <= 0`: `ValueError` |

## 2. Quy trình bốn bước

1. **Lời giải tính lại từ đầu**: Với mỗi ngày nhận phòng `d` từ `0` đến `n - k`, gọi `sum(nightly[d:d + k])` tốn $O(k)$ mỗi ngày → tổng $O(n \cdot k)$.
2. **Phần việc lặp thừa**: Hai kỳ nghỉ liền nhau `d` và `d + 1` dùng chung `k - 1` đêm ở giữa (`nightly[d + 1 : d + k]`), chỉ khác nhau đúng đêm đầu cũ (`nightly[d]`) và đêm cuối mới (`nightly[d + k]`).
3. **Kỹ thuật bỏ phần lặp (Cửa sổ trượt kích thước cố định)**: Tính tổng cửa sổ đầu `sum(nightly[:k])` một lần, sau đó mỗi bước trượt chỉ cập nhật `window_sum += nightly[i] - nightly[i - k]` trong $O(1)$.
4. **Cách đối chiếu**: So sánh kết quả cửa sổ trượt với lời giải tính lại bằng `sum(a[i:i+k])` trên 300 bộ dữ liệu ngẫu nhiên nhỏ, và đo hiệu năng trên `365.000` đêm (`k = 90.000`) phải xong dưới 2 giây.

## 3. Giải thuật window_totals và lưu đồ

- **B1**: Nếu `k <= 0` → báo `ValueError("số đêm phải lớn hơn 0")`.
- **B2**: Nếu `k > len(nightly)` → trả `[]`.
- **B3**: Tính `window_sum = sum(nightly[:k])`, khởi tạo `totals = [window_sum]`.
- **B4**: Với `i` từ `k` đến `len(nightly) - 1`: cập nhật `window_sum += nightly[i] - nightly[i - k]`, thêm `window_sum` vào `totals`.
- **B5**: Trả về `totals`.

```mermaid
flowchart TD
    S(["Bắt đầu window_totals(nightly, k)"]) --> C1{"k <= 0?"}
    C1 -- Có --> ERR(["ValueError: số đêm phải lớn hơn 0"])
    C1 -- Không --> C2{"k > len(nightly)?"}
    C2 -- Có --> EMP(["Trả []"])
    C2 -- Không --> INIT["window_sum = sum(nightly[:k]); totals = [window_sum]"]
    INIT --> LOOP{"i từ k đến n - 1?"}
    LOOP -- Hết --> RET(["Trả totals"])
    LOOP -- Còn --> SLIDE["window_sum += nightly[i] - nightly[i - k]; totals.append(window_sum)"] --> LOOP
```

## 4. Chạy tay k = 3

Trên `nightly = [800, 800, 950, 1200, 1200, 800, 750, 750, 800, 950, 1300, 1300, 850, 700]` (cửa sổ đầu ngày `0`: `800 + 800 + 950 = 2550`):

| i | Thêm nightly[i] | Bớt nightly[i - 3] | Tổng mới | Ngày nhận phòng |
|---:|---:|---:|---:|---:|
| 3 | `1200` | `800` | `2950` | 1 |
| 4 | `1200` | `800` | `3350` | 2 |
| 5 | `800` | `950` | `3200` | 3 |
| 6 | `750` | `1200` | `2750` | 4 |
| 7 | `750` | `1200` | `2300` | 5 |
| 8 | `800` | `800` | `2300` | 6 |

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `cheapest_stay([500, 300, 300, 500, 300, 300], 2)` (bằng giá) | `(1, 600)` | `(1, 600)` |
| `window_totals(NIGHTLY, 1)` / `window_totals(NIGHTLY, 14)` | Chính bảng giá / `[13150]` | Khớp (`[800, 800, 950, ...]` / `[13150]`) |
| `stay_report(NIGHTLY, 15, 9999)` (`k > n`) | `['15 đêm: bảng giá chỉ có 14 đêm']` | `['15 đêm: bảng giá chỉ có 14 đêm']` |
| `stays_within(NIGHTLY, 3, 2500)` / `2000` | `[5, 6, 7]` / `[]` | `[5, 6, 7]` / `[]` |
| `window_totals(NIGHTLY, 0)` (`k <= 0`) | `ValueError("số đêm phải lớn hơn 0")` | `ValueError("số đêm phải lớn hơn 0")` |
| `test_365000_dem_trong_2_giay` (`n=365000, k=90000`) | Xong dưới 2s | 6/6 test đạt trong `0.09s` |

## 6. Độ phức tạp, số phép cộng

- **Cách tính lại từ đầu**: Thời gian $O((n - k + 1) \cdot k)$, bộ nhớ phụ $O(n - k + 1)$. Với `n = 365.000`, `k = 90.000`: có $275.001$ kỳ nghỉ, mỗi kỳ `89.999` phép cộng → $275.001 \times 89.999 \approx \mathbf{2{,}475 \times 10^{10}}$ phép cộng.
- **Cửa sổ trượt**: Thời gian $O(n)$, bộ nhớ phụ $O(n - k + 1)$. Với `n = 365.000`, `k = 90.000`: cửa sổ đầu `89.999` phép cộng + `275.000` bước trượt (mỗi bước 1 cộng, 1 trừ) → tổng cộng/trừ chỉ $\approx \mathbf{640.000}$ phép tính (nhanh hơn hàng chục nghìn lần, chạy thực tế hết `0.09s`).
