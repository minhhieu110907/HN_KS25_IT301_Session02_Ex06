## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1 (2 cách xem)** | `sub_choice` (`str`: `"1"` hoặc `"2"`). Nếu `"2"`, nhập thêm `k` (`str` chuyển thành `int > 0`). | - Cách 1: Từng dòng `MÃ \| LOẠI \| TIỀN \| số dư TIỀN`.<br>- Cách 2: `k` dòng `MÃ \| LOẠI \| TIỀN` (mới nhất trước). | - `k` không phải số nguyên dương (`0`, `-2`, `1.5`, chữ): `Lỗi: Số giao dịch phải là số nguyên dương` |
| **2 (Ghi giao dịch)** | `kind_text` (`str`: `"THU"`/`"CHI"`, không phân biệt hoa thường), `amount_text` (`str` chuyển thành `int > 0`). | `Đã ghi <mã>. Số dư: <tiền>` | - Sai loại: `Lỗi: Loại giao dịch phải là THU hoặc CHI`<br>- Sai số tiền: `Lỗi: Số tiền phải là số nguyên dương`<br>- Chi vượt quỹ: `Lỗi: Không đủ tiền trong quỹ: số dư <tiền>` |
| **3 (2 báo cáo)** | `sub_choice` (`str`: `"1"` hoặc `"2"`). | - Cách 1: Tổng thu, tổng chi, số dư hiện tại.<br>- Cách 2: Tối đa 3 dòng khoản CHI lớn nhất. | - Chưa có khoản chi nào (Cách 2): `Chưa có khoản chi nào.` |
| **4 (Đo hiệu năng)** | Không cần nhập thêm. | Bảng 3 dòng ứng với $n = 20.000, 40.000, 80.000$ gồm: $n$, thời gian (ms) kèm hệ số tăng, `getsizeof` (byte). | Không có bẫy nhập liệu. |
| **Menu chính, menu phụ** | `choice` (`str`: `"1"`..`"5"`), `sub_choice` (`str`: `"1"`..`"2"`). | Chuyển vào chức năng tương ứng (hoặc thoát ở lựa chọn `"5"`). | - Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`<br>- Menu phụ sai: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

1. Khởi tạo `book = make_book()` (sao chép 6 giao dịch mẫu với quỹ đầu ca `OPENING = 2.000.000đ`).
2. Bắt đầu vòng lặp vô hạn `while True`:
   - Hiển thị menu chính 5 lựa chọn.
   - Đọc chuỗi lựa chọn từ người dùng.
   - Nếu chọn `1` $\rightarrow$ gọi `view_menu(book)` (xem toàn bộ kèm số dư tích lũy hoặc xem $k$ giao dịch cuối).
   - Nếu chọn `2` $\rightarrow$ gọi `add_menu(book)` (nhập loại, số tiền $\rightarrow$ gọi `add_tx()` kiểm tra hợp lệ $\rightarrow$ cập nhật `book` hoặc bắt `ValueError` in thông báo lỗi).
   - Nếu chọn `3` $\rightarrow$ gọi `report_menu(book)` (tính tổng thu/chi/dư qua `totals()` hoặc lọc top 3 chi qua `top_expenses()`).
   - Nếu chọn `4` $\rightarrow$ gọi `benchmark_menu()` (chạy `benchmark()` với bộ kích thước `20000, 40000, 80000`).
   - Nếu chọn `5` $\rightarrow$ tính số dư cuối bằng `balance(book)`, in lời chào tạm biệt và `break` kết thúc chương trình.
   - Nếu nhập khác `1..5` $\rightarrow$ in thông báo lỗi menu chính và quay lại đầu vòng lặp.

## 3. Hai cách tính số dư từng dòng

| Cách | Số phép cộng với n giao dịch | Big-O | Ước tính với 40.000 |
|---|---|---|---|
| **Cộng lại từ đầu cho mỗi dòng** | $\sum_{i=1}^{n} i = \frac{n(n+1)}{2}$ phép cộng/trừ | $O(n^2)$ | Khoảng **800.020.000** phép tính ($\approx 15 - 30$ giây trên Python thuần, gây đơ màn hình). |
| **Một lượt duyệt** | Đúng $n$ phép cộng/trừ | $O(n)$ | Đúng **40.000** phép tính ($\approx 1.5 - 3$ ms, nhanh hơn hàng chục nghìn lần). |