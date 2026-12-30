# Phân tích lỗi: doanh thu theo khoảng ngày

## 1. Mảng cộng dồn và phép trừ hiện tại (ngày 3 đến 5)

- Với `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`, mảng cộng dồn là:
  `prefix = [0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]`
- Với câu hỏi **"ngày 3 đến 5"** (`first_day = 3, last_day = 5`), mã hiện tại tính:
  `prefix[5] - prefix[3] = 266 - 131 = 135`
- Thực chất, vì `prefix[5]` là tổng 5 ngày đầu (`revenue[0:5]`) và `prefix[3]` là tổng 3 ngày đầu (`revenue[0:3]`), phép trừ `prefix[5] - prefix[3]` chỉ cộng đoạn `revenue[3:5]`, tức là **ngày 4 và ngày 5** (`60 + 75 = 135`), bị bỏ sót doanh thu của ngày 3 (`51` triệu đồng).

## 2. Đổi ngày sang vị trí

Do trên lịch ngày đếm từ 1 còn trong danh sách chỉ số đếm từ 0, ngày `d` nằm ở chỉ số `d - 1`. Vì lát cắt `revenue[lo:hi]` lấy từ chỉ số `lo` đến `hi - 1`:

- Với **"ngày 3 đến hết ngày 5"**: ngày 3 ở chỉ số `lo = 3 - 1 = 2`, ngày 5 ở chỉ số `4` nên `hi = 4 + 1 = 5`. Đoạn cần cộng là `revenue[2:5]` (`51 + 60 + 75 = 186`), tương ứng phép trừ `prefix[5] - prefix[2] = 266 - 80 = 186`.
- Tổng quát cho **"ngày `first_day` đến hết ngày `last_day`"**: `lo = first_day - 1`, `hi = last_day`.

| Trên lịch | Đoạn revenue[lo:hi] | Phép trừ |
|---|---|---|
| ngày 3 đến 5 | `revenue[2:5]` (`lo = 2, hi = 5`) | `prefix[5] - prefix[2]` |
| ngày first_day đến last_day | `revenue[first_day - 1 : last_day]` (`lo = first_day - 1, hi = last_day`) | `prefix[last_day] - prefix[first_day - 1]` |

## 3. Khoảng một ngày

- Trong mã hiện tại, với mọi khoảng một ngày (`first_day == last_day == d`), hàm `period_total` tính `prefix[d] - prefix[d] = 0`. Vì trừ chính phần tử đó cho chính nó nên mọi khoảng một ngày đều ra `0`.
- Sau khi sửa, `period_total(prefix, 1, 1)` thực hiện phép trừ **`prefix[1] - prefix[0]`** = `42 - 0 = 42` triệu đồng.

## 4. Không truy cập ngoài mảng

- Mảng `prefix` có độ dài `n + 1` (với `n = len(revenue)`), nên các chỉ số hợp lệ chạy từ `0` đến `n`.
- Khi `1 <= first_day <= last_day <= n`:
  - Chỉ số `last_day` thỏa mãn `1 <= last_day <= n` (luôn nằm trong `[0, n]`).
  - Chỉ số `first_day - 1` thỏa mãn `0 <= first_day - 1 <= n - 1` (luôn nằm trong `[0, n]`).
- Vì cả hai chỉ số luôn nằm trong đoạn `[0, n]`, công thức `prefix[last_day] - prefix[first_day - 1]` không bao giờ truy cập ngoài mảng.
- Khi `first_day = 1`, chỉ số `first_day - 1 = 0`, nên phần tử được dùng để trừ là **`prefix[0]`** (có giá trị `0`).

## 5. Vì sao chậm

- **Dòng gây chậm:** `prefix = build_prefix(revenue)` nằm bên trong vòng lặp `for first_day, last_day in queries:` của hàm `answer_all` (dòng 18). Mỗi câu hỏi đều dựng lại toàn bộ mảng cộng dồn từ đầu thay vì dựng một lần duy nhất.
- **Số phép cộng với 20.000 ngày và 20.000 câu hỏi:**
  - Mỗi lần gọi `build_prefix(revenue)` thực hiện `20.000` phép cộng.
  - **Trước khi sửa:** gọi `build_prefix` `20.000` lần → khoảng `20.000 × 20.000 = 400.000.000` (400 triệu) phép cộng.
  - **Sau khi sửa:** chỉ gọi `build_prefix` đúng `1` lần trước vòng lặp → chỉ còn `20.000` phép cộng (cộng thêm `20.000` phép trừ để trả lời các câu hỏi, giảm 20.000 lần số phép cộng).

## 6. Khi dữ liệu thay đổi

- Nếu doanh thu của một ngày `d` bị sửa sau khi đã dựng `prefix`, mảng `prefix` sẽ không còn khớp với dữ liệu mới. Mọi câu hỏi có khoảng `[first_day, last_day]` chứa ngày `d` (`first_day <= d <= last_day`) đều trả về kết quả sai theo giá trị cũ.
- Để đúng trở lại, phải cập nhật lại toàn bộ các phần tử từ `prefix[d]` đến `prefix[n]` (tốn $O(n)$ mỗi lần sửa). Vì vậy mảng cộng dồn chỉ hiệu quả khi dữ liệu tĩnh (dựng một lần, truy vấn nhiều lần).

## 7. Độ phức tạp trước và sau khi sửa

Gọi $n$ là số ngày (`len(revenue)`) và $q$ là số câu hỏi (`len(queries)`):

- **Trước khi sửa:**
  - Thời gian: $O(q \cdot n)$ — mỗi trong $q$ câu hỏi đều dựng lại `prefix` tốn $O(n)$ và trừ tốn $O(1)$.
  - Bộ nhớ phụ: $O(n + q)$ — `prefix` dài $n + 1$ (được tạo mới ở mỗi lượt lặp) và danh sách kết quả `lines` dài $q$.
- **Sau khi sửa:**
  - Thời gian: $O(n + q)$ — dựng `prefix` một lần duy nhất tốn $O(n)$, sau đó trả lời $q$ câu hỏi với $O(1)$ mỗi câu.
  - Bộ nhớ phụ: $O(n + q)$ — lưu một mảng `prefix` dài $n + 1$ và danh sách kết quả `lines` dài $q$.

## 8. Bộ dữ liệu thử

Thử với mảng doanh thu mẫu `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`:

| Câu hỏi | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| Một ngày đầu: `[(1, 1)]` | `['Ngày 1 đến 1: 42 triệu đồng']` (`42`) | `['Ngày 1 đến 1: 42 triệu đồng']` |
| Một ngày cuối: `[(10, 10)]` | `['Ngày 10 đến 10: 63 triệu đồng']` (`63`) | `['Ngày 10 đến 10: 63 triệu đồng']` |
| Cả kỳ: `[(1, 10)]` | `['Ngày 1 đến 10: 550 triệu đồng']` (`42+38+51+60+75+80+47+39+55+63 = 550`) | `['Ngày 1 đến 10: 550 triệu đồng']` |
| Hai ngày liền nhau: `[(4, 5)]` | `['Ngày 4 đến 5: 135 triệu đồng']` (`60 + 75 = 135`) | `['Ngày 4 đến 5: 135 triệu đồng']` |
| Danh sách câu hỏi rỗng: `[]` | `[]` | `[]` |
