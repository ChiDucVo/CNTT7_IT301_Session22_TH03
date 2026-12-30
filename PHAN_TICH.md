# Phân tích và thiết kế: khung giờ đông chuyến của Be

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem số chuyến từng giờ** | Lựa chọn `"1"` (`str`) | In `0h: <số> chuyến` đến `23h: <số> chuyến` và cuối cùng `Có <n> giờ`. | Dữ liệu gốc giữ nguyên sau mọi thao tác (Bẫy 4). |
| **2. Khung giờ đông nhất** | Lựa chọn `"2"` (`str`), số giờ `k` (`str`) | `Đông nhất: <khung>, <tổng> chuyến` (ví dụ `17h-19h, 1410 chuyến`). | - Bằng nhau chọn khung sớm nhất (Bẫy 1: `k = 1` trả `8h-8h` thay vì `18h-18h`).<br>- `k = 1` và `k = 24` chạy đúng (Bẫy 2).<br>- `k` sai (`0`, `25`, chữ — Bẫy 3): in `Lỗi: Số giờ phải là số nguyên từ 1 đến <n>` ở CLI; hàm nghiệp vụ trả `None`. |
| **3. Khung giờ vắng nhất** | Lựa chọn `"3"` (`str`), số giờ `k` (`str`) | `Vắng nhất: <khung>, <tổng> chuyến`. | Bằng nhau chọn khung sớm nhất; `k` không hợp lệ báo `Lỗi: Số giờ phải là số nguyên từ 1 đến <n>` ở CLI, hàm nghiệp vụ trả `None`. |
| **4. Trung bình trượt** | Lựa chọn `"4"` (`str`), số giờ `k` (`str`) | `Trung bình trượt <k> giờ (<m> khung): <các giá trị làm tròn 1 chữ số thập phân cách nhau bởi dấu cách>`. | `k = 24` trả 1 khung; `k` không hợp lệ báo lỗi ở CLI, hàm nghiệp vụ trả `[]`. |
| **5. Thoát** | Lựa chọn `"5"` (`str`) | `Tạm biệt!` và kết thúc chương trình. | Lựa chọn menu ngoài `1..5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` (chương trình không dừng). |

## 2. Luồng chương trình

```text
B1: Khởi tạo trips = make_trips() (24 giờ).
B2: Lặp vô hạn:
    - Gọi show_menu() in 5 chức năng.
    - Đọc lựa chọn choice từ bàn phím.
    - choice == "1": in số chuyến 24 giờ và tổng số giờ.
    - choice == "2": đọc k -> check_window -> busiest -> in "Đông nhất: ..."; lỗi in "Lỗi: ...".
    - choice == "3": đọc k -> check_window -> quietest -> in "Vắng nhất: ..."; lỗi in "Lỗi: ...".
    - choice == "4": đọc k -> check_window -> moving_average -> in "Trung bình trượt ..."; lỗi in "Lỗi: ...".
    - choice == "5": in "Tạm biệt!" và thoát vòng lặp.
    - Khác: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.".
```

## 3. Các bước, lưu đồ của `window_sums`; chạy tay `k = 3`

### Giải thuật `window_sums(trips, k)`
- **B1:** Nếu `k <= 0` hoặc `k > len(trips)` (hoặc không phải số nguyên hợp lệ), trả về `[]`.
- **B2:** Tính tổng khung đầu tiên `current_sum = sum(trips[:k])` và khởi tạo `sums = [current_sum]`.
- **B3:** Với mỗi `right_idx` từ `k` đến `len(trips) - 1`:
  - Cập nhật `current_sum += trips[right_idx] - trips[right_idx - k]` (thêm giờ mới vào bên phải, bỏ giờ cũ nhất bên trái).
  - Thêm `current_sum` vào cuối `sums`.
- **B4:** Trả về `sums`.

### Lưu đồ

```text
[Bắt đầu] -> (k <= 0 hoặc k > len(trips)?) -- Đúng --> [Trả []]
                   | Sai
                   v
      [current_sum = sum(trips[:k])]
      [sums = [current_sum], right_idx = k]
                   |
                   v
       (right_idx < len(trips)?) -- Sai --> [Trả sums]
                   | Đúng
                   v
   [current_sum += trips[right_idx] - trips[right_idx - k]]
   [sums.append(current_sum); right_idx += 1]
                   `---> (Quay lại kiểm tra right_idx < len(trips))
```

### Chạy tay `k = 3` cho 5 khung đầu trên `make_trips()` (`[40, 25, 15, 10, 20, 60, 180, ...]`)

| Khung | Giờ thêm vào | Giờ bỏ ra | Tổng |
|---|---|---|---|
| `0h-2h` | *(khung đầu `0h, 1h, 2h`: `40 + 25 + 15`)* | *(không)* | **`80`** |
| `1h-3h` | `3h` (`10`) | `0h` (`40`) | `80 + 10 - 40 =` **`50`** |
| `2h-4h` | `4h` (`20`) | `1h` (`25`) | `50 + 20 - 25 =` **`45`** |
| `3h-5h` | `5h` (`60`) | `2h` (`15`) | `45 + 60 - 15 =` **`90`** |
| `4h-6h` | `6h` (`180`) | `3h` (`10`) | `90 + 180 - 10 =` **`260`** |

## 4. Số khung; dấu so sánh trong `busiest`

- **Số khung khi có `n` giờ và khung dài `k` giờ:** Có đúng **`n - k + 1` khung** (khi $1 \le k \le n$), vì giờ bắt đầu hợp lệ chạy từ `0` đến `n - k`.
- **Vì sao `k > n` thì không có khung nào:** Để tạo được một khung gồm `k` giờ liên tiếp thì cần ít nhất `k` phần tử; khi `k > n`, số giờ hiện có không đủ một khung hoàn chỉnh (`n - k + 1 <= 0`), nên phải trả về `[]` (hoặc `None`) mà không gây lỗi chỉ số.
- **Dấu so sánh trong `busiest`:** Phải dùng dấu **`>`** (lớn hơn hẳn), **không** dùng `>=`:
  - **Ví dụ giờ `8` và giờ `18` (`k = 1`):** Cả hai giờ đều có `510` chuyến.
    - Khi duyệt tới giờ `8`, `510 > 420` (đúng) $\rightarrow$ ghi nhận `best_start = 8`, `best_total = 510`.
    - Khi duyệt tới giờ `18`, với dấu `>`, phép kiểm tra `510 > 510` là **`False`** $\rightarrow$ giữ nguyên khung sớm nhất **`8h-8h`**.
    - Nếu dùng `>=`, `510 >= 510` là `True` nên sẽ ghi đè thành `18h-18h` (chọn nhầm khung muộn hơn như lỗi bản cũ).

## 5. Số phép cộng và Big-O

Với `n = 300.000` giờ và khung `k = 100.000` giờ (có `300.000 - 100.000 + 1 = 200.001` khung):
- **Bản cũ (cộng lại từng khung):** Mỗi trong `200.001` khung cộng `100.000 - 1 = 99.999` lần $\rightarrow$ $200.001 \times 99.999 \approx \mathbf{20.000.000.000}$ **(gần 20 tỷ) phép cộng**.
  - **Big-O bản cũ:** Thời gian **$O(n \cdot k)$**, trường hợp xấu nhất khi $k \approx n/2$ là $O(n^2)$.
- **Bản mới (cửa sổ trượt):** Khung đầu tiên tốn `99.999` phép cộng; `200.000` khung tiếp theo mỗi bước thực hiện đúng **1 phép cộng và 1 phép trừ** (tổng `400.000` phép cộng/trừ cho phần trượt) $\rightarrow$ tổng cộng khoảng **500.000 phép tính** (xong trong chưa tới 0,1 giây).
  - **Big-O bản mới (`window_sums`, `busiest`, `quietest`, `moving_average`):** Thời gian **$O(n)$** (không phụ thuộc vào độ lớn của $k$), bộ nhớ phụ **$O(n)$** để lưu danh sách kết quả `n - k + 1` khung (`busiest`/`quietest` có thể viết $O(1)$ bộ nhớ nếu trượt trực tiếp, ở đây tái dùng `window_sums` vẫn chạy hết trong tích tắc).
