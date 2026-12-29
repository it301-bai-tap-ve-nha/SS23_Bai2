# Phân tích lỗi: ghép hai phòng vừa đúng ngân sách

## 1. Chạy tay mã hiện tại (ngân sách 1040)

Danh sách `prices = [450, 520, 610, 700, 780, 890, 950]` (`len = 7`).
Khởi tạo: `lo = 0`, `hi = 6`, `steps = 0`.

| Vòng | lo | hi | Tổng | steps | Quyết định |
|---|---|---|---|---|---|
| 1 | 0 | 6 | 450 + 950 = 1400 | 1 | 1400 > 1040 -> hi = 5 |
| 2 | 0 | 5 | 450 + 890 = 1340 | 2 | 1340 > 1040 -> hi = 4 |
| 3 | 0 | 4 | 450 + 780 = 1230 | 3 | 1230 > 1040 -> hi = 3 |
| 4 | 0 | 3 | 450 + 700 = 1150 | 4 | 1150 > 1040 -> hi = 2 |
| 5 | 0 | 2 | 450 + 610 = 1060 | 5 | 1060 > 1040 -> hi = 1 |
| 6 | 0 | 1 | 450 + 520 = 970 | 6 | 970 < 1040 -> lo = 1 |
| 7 | 1 | 1 | 520 + 520 = 1040 | 6 | 1040 == 1040 -> return ((1, 1), 6) |

Vòng đáng lẽ không được chạy: vòng 7 (`lo = 1`, `hi = 1`), vì hai con trỏ đã gặp nhau tại cùng một phòng `520` (chỉ số `1`), không còn cặp hai phòng khác nhau nào nữa.

## 2. Lỗi ghép một phòng với chính nó

- Dòng gây lỗi: `while lo <= hi:` (dòng 7), phải sửa thành `while lo < hi:`.
- Lỗi trái với **B2 của giải thuật** (*"hai con trỏ đã gặp nhau thì báo không có"*). Khi `lo == hi`, `prices[lo] + prices[hi]` tự cộng một phòng với chính nó (gây sai cho cả ngân sách `1040` lẫn danh sách chỉ có một phòng `[700]` với ngân sách `1400`).
- Ngân sách `1310` không lộ ra lỗi này vì hàm tìm thấy cặp hợp lệ `(2, 3)` (`610 + 700 = 1310`) ngay khi `lo < hi` và `return` trước khi hai con trỏ chạm nhau.

## 3. Lỗi thiếu bước ở lần tìm thấy

- Dòng gây lỗi: `steps += 1` (dòng 11) nằm **sau** khối `if total == budget: return (lo, hi), steps`.
- Khi tổng đúng bằng ngân sách, hàm thoát ngay bằng `return` nên không cộng bước cho lần tính tổng cuối cùng (làm `1400` ghi `0` bước thay vì `1`, và `1310` ghi `5` bước thay vì `6`).
- Lỗi trái với **B3 của giải thuật** (*"tính tổng hai giá, tăng số bước; bằng ngân sách thì trả cặp vị trí"*).

## 4. Vì sao trường hợp không có cặp lại thừa một bước

- Cũng do điều kiện `while lo <= hi:`. Sau 6 bước hợp lệ trên list 7 phần tử:
  - Với ngân sách `2000`: `lo` tăng lên `6 == hi`.
  - Với ngân sách `800`: `hi` giảm xuống `0 == lo`.
- Thay vì dừng ở `n - 1 = 6` bước, vòng lặp chạy thêm vòng thứ 7 với `lo == hi`. Vì `prices[lo] + prices[lo]` khác ngân sách nên không rơi vào `return`, mã đi tiếp xuống `steps += 1` và đẩy số bước từ `6` lên `7`.

## 5. Chạy tay sau khi sửa (ngân sách 1310)

Khởi tạo: `lo = 0`, `hi = 6`, `steps = 0`.

| Bước | lo | hi | Tổng | steps | Quyết định |
|---|---|---|---|---|---|
| 1 | 0 | 6 | 450 + 950 = 1400 | 1 | 1400 > 1310 -> hi = 5 |
| 2 | 0 | 5 | 450 + 890 = 1340 | 2 | 1340 > 1310 -> hi = 4 |
| 3 | 0 | 4 | 450 + 780 = 1230 | 3 | 1230 < 1310 -> lo = 1 |
| 4 | 1 | 4 | 520 + 780 = 1300 | 4 | 1300 < 1310 -> lo = 2 |
| 5 | 2 | 4 | 610 + 780 = 1390 | 5 | 1390 > 1310 -> hi = 3 |
| 6 | 2 | 3 | 610 + 700 = 1310 | 6 | 1310 == 1310 -> return ((2, 3), 6) |

Kết quả: `Ngân sách 1310: phòng 2 và 3 (610 + 700), 6 bước`.

## 6. Số bước nhiều nhất với 5.000 phòng

- Hai con trỏ (`find_rooms`): tối đa $n - 1 = 5.000 - 1 = 4.999$ bước.
- Vét cạn (hai vòng lặp lồng nhau): tối đa $\frac{n(n - 1)}{2} = \frac{5.000 \times 4.999}{2} = 12.497.500$ cặp.

## 7. Độ phức tạp, điều kiện đã xếp

- Thời gian: `O(n)` (mỗi bước dịch `lo` hoặc `hi` loại đúng 1 phần tử).
- Bộ nhớ phụ: `O(1)` (chỉ dùng vài biến `lo`, `hi`, `steps`, `total`).
- Nếu list giá chưa xếp, hàm **không còn đúng** vì hướng dịch con trỏ dựa trên giả thiết giá tăng dần.
  - Ví dụ 3 phòng: `prices = [500, 900, 400]`, `budget = 1400` (cặp đúng là phòng `0` và `1`: `500 + 900 = 1400`). Hai con trỏ tính `500 + 400 = 900 < 1400 -> lo = 1`, rồi `900 + 400 = 1300 < 1400 -> lo = 2`, dừng và trả `(None, 2)` (bỏ sót cặp đúng).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng: `find_rooms([], 1400)` | `(None, 0)` | `(None, 0)` |
| Một phòng: `find_rooms([700], 1400)` | `(None, 0)` | `(None, 0)` |
| Hai phòng cùng giá: `find_rooms([520, 520], 1040)` | `((0, 1), 1)` | `((0, 1), 1)` |
| Ngân sách bằng hai lần một giá: `find_rooms(PRICES, 1040)` | `(None, 6)` | `(None, 6)` |
| Ngân sách nhỏ hơn mọi tổng: `find_rooms(PRICES, 800)` | `(None, 6)` | `(None, 6)` |