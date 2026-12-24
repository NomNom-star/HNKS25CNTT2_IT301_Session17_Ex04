# Phân tích lỗi: hai nút sắp xếp chuyến

## 1. by_price hiện tại: khóa và kết quả

Trong mã nguồn ban đầu (`trips.sort(key=lambda t: t[2])`), hàm chỉ lấy giá `t[2]` làm khóa mà thiếu giờ khởi hành `t[1]`. Với danh sách đầu vào theo thứ tự mở bán:

| Chuyến | Khóa (`t[2]`) | Vị trí trong kết quả |
|---|---|---|
| `FT105` (`13:00`, 290, 4.6) | `290` | 4 |
| `FT103` (`09:15`, 250, 4.6) | `250` | 1 |
| `FT102` (`07:00`, 310, 4.8) | `310` | 6 |
| `FT108` (`06:30`, 290, 4.9) | `290` | 5 |
| `FT101` (`05:30`, 250, 4.8) | `250` | 2 |
| `FT110` (`10:00`, 275, 4.6) | `275` | 3 |

- **Kết quả trả về hiện tại:** `FT103, FT101, FT110, FT105, FT108, FT102`.
- **Vì sao `FT103` đứng trước `FT101` và vai trò của tính ổn định:**
  - Cả `FT103` (`09:15`, giá `250`) và `FT101` (`05:30`, giá `250`) đều có chung khóa sắp xếp là `250` do khóa không có tiêu chí phụ `t[1]`.
  - Thuật toán sắp xếp của Python (Timsort) có **tính ổn định (stability)**: khi hai phần tử có khóa bằng nhau, chúng giữ nguyên thứ tự tương đối như trong list đầu vào.
  - Vì list đầu vào đang lưu theo **thứ tự mở bán** (không phải thứ tự giờ khởi hành) và `FT103` xuất hiện trước `FT101` trong list vào, nên sau khi xếp, `FT103` (`09:15`) vẫn đứng trước `FT101` (`05:30`). (Tương tự, ở nhóm giá `290`, `FT105` giờ `13:00` cũng đứng trước `FT108` giờ `06:30`).

## 2. Lỗi làm mất thứ tự mở bán

- **Dòng gây lỗi:** Dòng 3 trong mã nguồn gốc: `trips.sort(key=lambda t: t[2])`.
- **Giải thích:**
  - Phương thức `list.sort()` sắp xếp **tại chỗ (in-place)**, tức là thay đổi trực tiếp thứ tự phần tử bên trong chính đối tượng list `trips` được truyền vào, không tạo list mới như `sorted(...)`.
  - Sau khi `trips.sort(...)` chạy xong, lệnh `return trips` (dòng 4) trả về chính tham chiếu tới đối tượng `trips` đã bị biến đổi đó. Vì vậy dòng in đầu (`print("Giá thấp đến cao:", codes(by_price(trips)))`) vẫn nhận được list đã xếp và in ra danh sách theo giá.
  - Tuy nhiên, biến `trips` ở đoạn chạy thử và tham số `trips` trong `by_price` trỏ tới **cùng một đối tượng list**, nên việc sửa tại chỗ đã ghi đè mất thứ tự mở bán ban đầu. Khi đến dòng in cuối (`print("Thứ tự mở bán:", codes(trips))`), `trips` không còn thứ tự mở bán gốc mà in ra thứ tự đã bị xếp theo giá (`FT103, FT101, FT110, FT105, FT108, FT102`).

## 3. Nếu viết return trips.sort(...)

- Phương thức `list.sort()` sắp xếp tại chỗ và luôn trả về **`None`**.
- Do đó, nếu viết `return trips.sort(key=...)`, hàm `by_price(trips)` sẽ trả về **`None`** (đồng thời vẫn làm thay đổi list `trips` tại chỗ).
- Khi chạy dòng in đầu `print("Giá thấp đến cao:", codes(by_price(trips)))`, hàm `codes(None)` thực hiện `", ".join(t[0] for t in trips)` với `trips = None` và lập tức ném ngoại lệ:
  - `TypeError: 'NoneType' object is not iterable` (tại dòng 14 trong `codes`).

## 4. by_rating hiện tại: khóa và kết quả

Trong mã nguồn ban đầu: `sorted(trips, key=lambda t: (t[3], t[2]), reverse=True)`.

- **Khóa `(điểm, giá)` của sáu chuyến theo thứ tự đầu vào:**
  - `FT105`: `(4.6, 290)`
  - `FT103`: `(4.6, 250)`
  - `FT102`: `(4.8, 310)`
  - `FT108`: `(4.9, 290)`
  - `FT101`: `(4.8, 250)`
  - `FT110`: `(4.6, 275)`
- **Thứ tự sau khi sắp xếp với `reverse=True`:**
  - `FT108` `(4.9, 290)` → `FT102` `(4.8, 310)` → `FT101` `(4.8, 250)` → `FT105` `(4.6, 290)` → `FT110` `(4.6, 275)` → `FT103` `(4.6, 250)`
  - Chuỗi kết quả: `FT108, FT102, FT101, FT105, FT110, FT103`.
- **Các nhóm bằng điểm bị sai:** Do `reverse=True` đảo chiều cả tuple khóa `(t[3], t[2])`, các chuyến cùng điểm bị xếp theo **giá giảm dần** (giá cao trước) thay vì **giá tăng dần** (giá thấp trước):
  - **Nhóm `4.8` điểm:** `FT102` (giá `310`) đứng trước `FT101` (giá `250`). Đúng phải là `FT101, FT102`.
  - **Nhóm `4.6` điểm:** `FT105` (giá `290`) → `FT110` (giá `275`) → `FT103` (giá `250`). Đúng phải là `FT103, FT110, FT105`.

## 5. Khóa đúng cho hai hàm

- **`by_price(trips)`:** `sorted(trips, key=lambda t: (t[2], t[1]))`
  - Tiêu chí chính `t[2]`: giá tăng dần.
  - Tiêu chí phụ `t[1]`: giờ khởi hành `"HH:MM"` tăng dần (sớm trước).
- **`by_rating(trips)`:** `sorted(trips, key=lambda t: (-t[3], t[2]))`
  - Tiêu chí chính `-t[3]`: điểm đánh giá đổi dấu.
  - Tiêu chí phụ `t[2]`: giá tăng dần.
- **Vì sao khóa của `by_rating` không cần `reverse=True`:**
  - `reverse=True` đảo chiều toàn bộ tuple khóa, khiến cả điểm lẫn giá cùng giảm dần. Trong khi đặc tả yêu cầu hai chiều ngược nhau: điểm **giảm dần**, nhưng khi cùng điểm thì giá **tăng dần**.
  - Khi đổi dấu cột số cần giảm dần thành `-t[3]`, điểm càng cao thì giá trị `-t[3]` càng nhỏ (ví dụ `-4.9 < -4.8 < -4.6`). Nhờ đó chỉ cần sắp xếp tăng dần mặc định (`reverse=False`), `sorted` sẽ đưa điểm cao nhất lên trước và khi `-t[3]` bằng nhau sẽ tự động xếp `t[2]` theo chiều tăng dần (giá thấp trước).

## 6. by_rating bằng hai lượt

Có thể viết `by_rating` bằng hai lượt `sorted` dựa trên **tính ổn định** của `sorted`: sắp xếp theo **tiêu chí phụ trước** (giá tăng dần), sau đó sắp xếp kết quả đó theo **tiêu chí chính sau** (điểm giảm dần):

```python
def by_rating_two_pass(trips):
    step1 = sorted(trips, key=lambda t: t[2])               # Lượt 1: giá tăng dần
    return sorted(step1, key=lambda t: t[3], reverse=True)  # Lượt 2: điểm giảm dần
```

Vì `sorted` vẫn giữ tính ổn định ngay cả khi `reverse=True`, các chuyến có cùng `t[3]` ở lượt 2 sẽ giữ nguyên thứ tự giá tăng dần đã tạo ở lượt 1.

- **Kết quả tự chạy đối chiếu trên 6 chuyến tuyến TP.HCM – Đà Lạt:**
  - Dùng khóa tuple `(-t[3], t[2])`: `FT108, FT101, FT102, FT103, FT110, FT105`
  - Dùng hai lượt `sorted`: `FT108, FT101, FT102, FT103, FT110, FT105`
  - Hai kết quả trùng khớp hoàn toàn (`True`). (Tuy nhiên cách dùng khóa tuple gọn hơn và chỉ cần một lần sắp xếp/tạo list mới).

## 7. Độ phức tạp

`sorted` trong Python cài đặt bằng thuật toán **Timsort** (kết hợp Merge Sort và Insertion Sort) trên `n` chuyến (mỗi phép so sánh khóa tuple 2 phần tử tốn `O(1)`):

- **Độ phức tạp thời gian:**
  - Trường hợp trung bình và xấu nhất: `O(n log n)`.
  - Trường hợp tốt nhất (dữ liệu đã có thứ tự hoặc gần có thứ tự theo khóa): `O(n)` nhờ Timsort tận dụng các đoạn đã sắp xếp sẵn (runs).
- **Độ phức tạp bộ nhớ phụ (không gian):**
  - `O(n)`: `sorted` luôn cấp phát một list mới kích thước `n` để trả về (giữ nguyên list đầu vào), đồng thời CPython lưu các khóa tính từ `key=` và Timsort dùng bộ đệm phụ tối đa `n / 2` phần tử khi trộn.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng: `[]` | `by_price`: `[]` (`""`)<br>`by_rating`: `[]` (`""`)<br>List gốc giữ nguyên `[]` | `by_price`: `[]` (`""`)<br>`by_rating`: `[]` (`""`)<br>List gốc giữ nguyên `[]` (`unchanged=True`) |
| Một chuyến: `[("FT105", "13:00", 290, 4.6)]` | `by_price`: `FT105`<br>`by_rating`: `FT105`<br>List gốc giữ nguyên | `by_price`: `FT105`<br>`by_rating`: `FT105`<br>List gốc giữ nguyên (`unchanged=True`) |
| Ba chuyến cùng giá khác giờ: `[("FT201", "11:30", 250, 4.9), ("FT202", "06:00", 250, 4.5), ("FT203", "09:15", 250, 4.7)]` | `by_price`: `FT202, FT203, FT201`<br>`by_rating`: `FT201, FT203, FT202`<br>List gốc giữ nguyên | `by_price`: `FT202, FT203, FT201`<br>`by_rating`: `FT201, FT203, FT202`<br>List gốc giữ nguyên (`unchanged=True`) |
| Ba chuyến cùng điểm khác giá: `[("FT301", "08:00", 300, 4.6), ("FT302", "10:00", 250, 4.6), ("FT303", "07:00", 275, 4.6)]` | `by_price`: `FT302, FT303, FT301`<br>`by_rating`: `FT302, FT303, FT301`<br>List gốc giữ nguyên | `by_price`: `FT302, FT303, FT301`<br>`by_rating`: `FT302, FT303, FT301`<br>List gốc giữ nguyên (`unchanged=True`) |
