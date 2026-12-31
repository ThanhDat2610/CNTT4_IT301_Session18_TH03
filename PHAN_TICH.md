# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch theo tiêu chí | `criterion` (`str`, sau `strip()` là `"1"`, `"2"` hoặc `"3"`) | Danh sách 6 dòng dạng `STT. <mã> \| <giờ> \| P<phòng> \| <phim> \| <ghế> ghế` xếp theo tiêu chí, không sửa lịch gốc `shows`. | Bẫy 1 (cùng 42 ghế): `S03` (09:15) -> `S06` (19:30, P1) -> `S01` (19:30, P3). Bẫy 2 (cùng giờ): 09:15 có `S02` (P1) trước `S03` (P2); 19:30 có `S06` (P1) trước `S01` (P3). Bẫy 3: `shows` giữ nguyên thứ tự lên lịch. Bẫy 5: xếp 20.000 suất bằng 1 lần `sorted` trong < 2 giây. Nhập sai tiêu chí: `Lỗi: Tiêu chí phải là 1, 2 hoặc 3`. |
| 2. Đặt vé | `code` (`str`, không phân biệt hoa thường), `seats_text` (`str`, số nguyên từ `1` đến số ghế trống) | Trừ số ghế trống trực tiếp trên suất trong `shows` và in `Đã đặt vé suất <mã>, còn <n> ghế`. | Bẫy 4: không tìm thấy mã -> `Lỗi: Không có suất <MÃ>`; suất 0 ghế -> `Lỗi: Suất <mã> đã hết vé`; số vé không hợp lệ (`0`, âm, thập phân, rỗng, chữ, hoặc `>` ghế trống) -> `Lỗi: Số vé phải từ 1 đến <ghế trống>`. |
| 3. Xem suất còn vé | Không cần nhập thêm | Danh sách mới chỉ gồm các suất có `ghế trống > 0`, xếp như tiêu chí 1 (giờ tăng, cùng giờ phòng tăng). | Bẫy 4: `S04` (0 ghế) và mọi suất sau khi đặt về 0 ghế (như `S05` sau khi đặt 80 vé) không còn xuất hiện. |
| 4. Thoát | Lựa chọn menu `"4"` (`str`) | In `Tạm biệt!` và kết thúc vòng lặp. | Nhập ngoài `1`–`4`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` (không dừng chương trình). |

## 2. Luồng chương trình

1. Khởi tạo `shows = make_shows()`.
2. Lặp vô hạn cho đến khi người dùng chọn `"4"`:
   - Gọi `show_menu()`, đọc `choice = input("Chọn chức năng (1-4): ").strip()`.
   - Nếu `choice == "1"`:
     - In menu phụ (1: giờ chiếu, 2: nhiều ghế trống nhất, 3: tên phim).
     - Đọc `criterion`.
     - Trong `try`: gọi `show_rows(sort_shows(shows, criterion))`.
     - Trong `except ValueError as error`: in `Lỗi: <error>`.
   - Nếu `choice == "2"`:
     - Đọc `code`, `seats_text`.
     - Trong `try`: gọi `booked_code, remaining = book(shows, code, seats_text)` và in `Đã đặt vé suất <booked_code>, còn <remaining> ghế`.
     - Trong `except ValueError as error`: in `Lỗi: <error>`.
   - Nếu `choice == "3"`:
     - Gọi `show_rows(still_open(shows))`.
   - Nếu `choice == "4"`:
     - In `Tạm biệt!` và thoát vòng lặp (`break`).
   - Ngược lại:
     - In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.`.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

Mỗi suất là list `[mã, phim, giờ, phòng, ghế trống]` ứng với chỉ số `0..4`.

| Tiêu chí | Khóa tuple | Ý nghĩa |
|---|---|---|
| `"1"` | `(show[2], show[3])` | Giờ chiếu tăng (`"HH:MM"` so sánh đúng theo thứ tự từ điển), cùng giờ thì phòng tăng. |
| `"2"` | `(-show[4], show[2], show[3])` | Đổi dấu số ghế trống để ghế nhiều hơn có khóa nhỏ hơn (giảm dần), cùng ghế thì giờ tăng, cùng giờ thì phòng tăng. |
| `"3"` | `(show[1], show[2])` | Tên phim A-Z, cùng tên phim thì giờ chiếu tăng. |

**Cách Python so sánh hai tuple:** so sánh lần lượt từng phần tử từ trái sang phải (lexicographical order). Gặp cặp phần tử đầu tiên khác nhau thì dùng kết quả so sánh đó để quyết định thứ tự; các phần tử sau chỉ được xét khi mọi phần tử trước đều bằng nhau.

**Chạy tay tiêu chí 2 trên 6 suất mẫu:**

| Suất | Dữ liệu `[mã, phim, giờ, phòng, ghế]` | Khóa `(-ghế, giờ, phòng)` |
|---|---|---|
| `S01` | `["S01", "Lật Mặt 8", "19:30", 3, 42]` | `(-42, "19:30", 3)` |
| `S02` | `["S02", "Doraemon", "09:15", 1, 120]` | `(-120, "09:15", 1)` |
| `S03` | `["S03", "Lật Mặt 8", "09:15", 2, 42]` | `(-42, "09:15", 2)` |
| `S04` | `["S04", "Mai", "21:50", 1, 0]` | `(0, "21:50", 1)` |
| `S05` | `["S05", "Doraemon", "14:00", 2, 80]` | `(-80, "14:00", 2)` |
| `S06` | `["S06", "Mai", "19:30", 1, 42]` | `(-42, "19:30", 1)` |

Xếp tăng dần theo khóa tuple:
1. `S02`: `(-120, "09:15", 1)`
2. `S05`: `(-80, "14:00", 2)`
3. `S03`: `(-42, "09:15", 2)`
4. `S06`: `(-42, "19:30", 1)`
5. `S01`: `(-42, "19:30", 3)`
6. `S04`: `(0, "21:50", 1)`

Thứ tự kết quả: `S02 -> S05 -> S03 -> S06 -> S01 -> S04`.

## 4. Vì sao `reverse=True` sai

Tham số `reverse=True` đảo chiều so sánh của **toàn bộ tuple**, không chỉ riêng trường số ghế trống.

Xét nhóm 3 suất cùng 42 ghế với khóa `(ghế trống, giờ, phòng)`:
- `S01`: `(42, "19:30", 3)`
- `S03`: `(42, "09:15", 2)`
- `S06`: `(42, "19:30", 1)`

Khi xếp với `reverse=True`:
- Vì `"19:30" > "09:15"`, hai suất `S01` và `S06` bị đẩy lên trước `S03` (giờ muộn trước giờ sớm).
- Vì `3 > 1`, `S01` (phòng 3) bị đẩy lên trước `S06` (phòng 1).
- Thứ tự sai trong nhóm 42 ghế: `S01 (19:30, P3) -> S06 (19:30, P1) -> S03 (09:15, P2)`.
- Thứ tự sai trên toàn bộ 6 suất: `S02 -> S05 -> S01 -> S06 -> S03 -> S04` (đúng phải là `S02 -> S05 -> S03 -> S06 -> S01 -> S04`).

Ngược lại, khi chỉ đổi dấu số ghế `(-ghế, giờ, phòng)` và không dùng `reverse=True`, số ghế giảm dần còn giờ chiếu và phòng chiếu vẫn tăng dần trong cùng một lần `sorted`.

## 5. Big-O, `sorted` và `list.sort()`

- **Big-O của `sort_shows`:**
  - Thời gian: `O(n log n)` trong trường hợp trung bình và xấu nhất (Python dùng Timsort; tốt nhất `O(n)` nếu dữ liệu đã có thứ tự), với `n` là số suất chiếu. Mỗi phần tử chỉ tính khóa tuple đúng một lần (Decorate-Sort-Undecorate), nên 20.000 suất xếp xong rất nhanh.
  - Bộ nhớ phụ: `O(n)` để lưu list kết quả mới và mảng khóa tạm.
- **Vì sao `sorted()` trả list mới còn `list.sort()` trả `None`:**
  - `sorted(iterable, key=...)` làm việc trên mọi iterable và được thiết kế không làm thay đổi dữ liệu gốc, nên nó tạo và trả về một `list` mới. Nhờ vậy gọi `sort_shows` giữ nguyên thứ tự lên lịch ban đầu của `shows`.
  - `list.sort(key=...)` sắp xếp trực tiếp tại chỗ (in-place) để tiết kiệm bộ nhớ, và theo quy ước của Python, các phương thức sửa đổi đối tượng tại chỗ trả về `None` để nhắc người lập trình rằng đối tượng gốc đã bị thay đổi (tránh nhầm lẫn giữa trả về bản sao và sửa tại chỗ).
