# Phân tích và thiết kế: sơ đồ ghế CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem sơ đồ ghế | Không cần nhập thêm | Sơ đồ các hàng `A..E`, dòng `MÀN HÌNH` và dòng `Còn trống <a>/<n> ghế` | Không có bẫy |
| 2. Đặt ghế | Tên ghế (`str`, ví dụ `"C5"`, `"a5"`) | `Đã đặt ghế <GHẾ>.` | Sai dạng (`"5B"`, `"CC5"`, `""`): `Lỗi: Ghế không hợp lệ`; Ngoài phòng (`"F1"`, `"A11"`, `"A0"`): `Lỗi: Ghế ngoài phòng chiếu`; Đã đặt: `Lỗi: Ghế <GHẾ> đã có người đặt` |
| 3. Hủy ghế | Tên ghế (`str`, ví dụ `"c6"`) | `Đã hủy ghế <GHẾ>.` | Sai dạng / Ngoài phòng như trên; Ghế đang trống: `Lỗi: Ghế <GHẾ> chưa được đặt` |
| 4. Tìm ghế ngồi cùng nhau | Số người `k` (`str` -> `int`, 1–10) | `Gợi ý: <ghế đầu> đến <ghế cuối>` (ưu tiên hàng A trước, trái sang phải) | Không đủ `k` ghế liền nhau: `Không còn đủ ghế liền nhau`; Ngoài 1–10 hoặc không phải số nguyên: `Lỗi: Số người phải là số nguyên từ 1 đến 10` |
| 5. Thoát / Menu chính | Lựa chọn `"1"`–`"5"` (`str`) | Chọn `"5"`: `Chúc quý khách xem phim vui vẻ!` và thoát | Chọn sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo phòng mẫu `hall = make_sample_hall()` (5 hàng × 10 ghế với `A3, A4, C5, C6, C7, E1` đã đặt).
2. Lặp vô hạn (`while True`):
   - Gọi `show_menu()` và đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
   - Nếu `choice == "1"`: in `render(hall)` và `Còn trống {free}/{total} ghế`.
   - Nếu `choice == "2"` hoặc `"3"`: nhập tên ghế, gọi `book(hall, seat_text)` hoặc `cancel(hall, seat_text)` trong khối `try ... except ValueError` để in kết quả hoặc `Lỗi: {error}` mà không dừng chương trình.
   - Nếu `choice == "4"`: nhập số người, kiểm tra số nguyên `1 <= k <= 10` (sai thì in `Lỗi: ...`), gọi `find_block(hall, k)` và in gợi ý hoặc thông báo hết ghế liền nhau.
   - Nếu `choice == "5"`: in lời chào và `break`.
   - Ngược lại: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Sơ đồ tham chiếu; kiểm chứng bằng is

- **Cách sai `bad = [["."] * 3] * 2`:** Toán tử `* 2` trên list ngoài chỉ **nhân bản tham chiếu** tới cùng một list hàng duy nhất. Khi sửa `bad[0][0] = "X"`, `bad[1][0]` cũng thành `"X"` vì cả hai trỏ cùng một vùng nhớ:

```text
bad ──► [ ref_row, ref_row ]
             │        │
             ▼        ▼
          [".", ".", "."]   (cùng 1 list trong bộ nhớ)
```

- **Cách đúng `good = [["."] * 3 for _ in range(2)]`:** List comprehension chạy biểu thức `["."] * 3` độc lập ở mỗi vòng lặp, tạo ra các đối tượng list riêng biệt cho từng hàng:

```text
good ──► [ ref_0, ref_1 ]
             │       │
             ▼       ▼
      [".",".","."] [".",".","."]   (2 list khác nhau)
```

- **Kiểm chứng bằng `is` trong Python:**
  - `bad[0] is bad[1]` trả về `True` (dùng chung 1 đối tượng list).
  - `good[0] is good[1]` trả về `False` (hai đối tượng list hoàn toàn độc lập).

## 4. Công thức chỉ số và Big-O

- **Công thức đổi tên ghế (ví dụ `"C5"`) thành chỉ số `(row_idx, col_idx)`:**
  - Chuẩn hóa `cleaned = text.strip().upper()`.
  - Chỉ số hàng: `row_idx = ord(cleaned[0]) - 65` (với `'C'` có mã ASCII `67` $\Rightarrow 67 - 65 = 2$).
  - Chỉ số ghế: `col_idx = int(cleaned[1:]) - 1` (với `'5'` $\Rightarrow 5 - 1 = 4$).
  - Kết quả `"C5"` $\rightarrow (2, 4)$.

| Thao tác | Big-O theo R, C | Lý do |
|---|---|---|
| Đặt ghế (`book`) / Hủy ghế (`cancel`) | $O(1)$ | Đổi tên ghế sang `(row_idx, col_idx)` và truy cập/cập nhật trực tiếp `hall[row_idx][col_idx]` theo chỉ số trong thời gian hằng số |
| Đếm ghế trống (`free_count`) | $O(R \times C)$ | Phải duyệt qua toàn bộ $R$ hàng, mỗi hàng $C$ ghế để đếm số ô `"."` |
| Tìm khối ghế (`find_block`) | $O(R \times C)$ | Duyệt từng hàng (tối đa $R$ hàng), mỗi hàng quét một lượt $C$ ghế từ trái sang phải với biến đếm `streak` |
