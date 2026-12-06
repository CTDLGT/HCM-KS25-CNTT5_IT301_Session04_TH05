# Phân tích: lịch sử giao dịch ZaloPay

Bản tham khảo có hỗ trợ AI. Bản nộp AI-0 cần do người học tự thực hiện.

## Dữ liệu vào và kết quả

| Chức năng | Nhập | Kết quả và trường hợp biên |
|---|---|---|
| 1 | Chọn 1 | In số dư, cách tính và số giao dịch. Với tối đa 500 giao dịch, in khoản chi lớn nhất nếu có. Trùng số tiền lấy khoản xuất hiện trước. |
| 2 | Loại NAP/CHI và số tiền nguyên dương | Tạo mã tiếp theo nếu hợp lệ. Loại sai, tiền sai và chi quá số dư báo lỗi trước khi thay đổi lịch sử. Chi đúng số dư được phép. |
| 3 | Chọn 3 | Thêm 20.000 giao dịch giả lập, giữ lịch sử đang có và cấp mã tiếp nối. |
| 4 | Chọn 4 | Đo hai cách trên 200, 400, 800 giao dịch và báo kết quả thử đệ quy với 5.000 giao dịch. |
| 5 | Chọn 5 | In lời chào và thoát. |

Menu gọi chức năng theo lựa chọn, in lỗi nếu dữ liệu sai và hỏi lại. Lỗi chọn menu báo khoảng 1–5.

## Call stack và độ phức tạp

Ví dụ ba giao dịch nạp 10, chi 3, nạp 2:

```text
net_rec(i=0) → +10 + net_rec(i=1)
  net_rec(i=1) → -3 + net_rec(i=2)
    net_rec(i=2) → +2 + net_rec(i=3)
      net_rec(i=3) → 0
Quay về theo thứ tự 0 → 2 → -1 → 9
```

Đệ quy tăng chỉ số đến hết danh sách, giữ tối đa n + 1 khung của hàm và dùng O(n) bộ nhớ phụ. Vòng lặp cộng vào một biến tổng, dùng O(1) bộ nhớ phụ. Cả hai duyệt đúng n giao dịch, thời gian O(n). `largest_spend` cũng tăng chỉ số, chọn phần tử hiện tại nếu nó là khoản chi và lớn hơn hoặc bằng kết quả phía sau.

Giới hạn thực tế `sys.getrecursionlimit()` là 1.000. Bản đệ quy với 5.000 giao dịch vượt giới hạn. Tăng giới hạn sẽ vẫn tích lũy khung gọi khi lịch sử dài hơn, trong khi vòng lặp dùng bộ nhớ phụ cố định. `balance` chọn đệ quy đến 500, dùng vòng lặp từ 501 giao dịch.

## Số đo thực tế

Python 3.12.9 trên Windows 11, Intel Core i7-1355U. Mỗi giá trị là thời gian trung bình 20 lần chạy bằng `timeit`, quy đổi sang mili giây.

| Giao dịch | Đệ quy (ms) | Vòng lặp (ms) |
|---:|---:|---:|
| 200 | 0,027 | 0,007 |
| 400 | 0,058 | 0,014 |
| 800 | 0,136 | 0,030 |

Vòng lặp nhanh hơn trên cả ba mức đo. Phép đo bổ sung với 100.000 giao dịch mất 4,231 ms cho lời gọi `balance`, chưa tính tạo dữ liệu.

## Kết quả chạy và điểm lệch của bộ kiểm tra

| Lệnh | Dữ liệu và mong đợi | Thực tế |
|---|---|---|
| `python -B kiem_tra.py` | Kiểm tra số dư mẫu 411.000đ, lịch sử dài, khoản chi, dữ liệu sai, benchmark và menu. | 6/7. Mục CLI dừng ở chuỗi mong đợi 20.006 giao dịch. |
| `python -B -` với kịch bản CLI của giảng viên | Giữ cùng đầu vào. So lại các dòng kết quả với cách cộng dồn trong đề. | Có 20.007 giao dịch và lịch sử được tính bằng vòng lặp. Mọi thông báo còn lại đúng thứ tự. Bản đệ quy 5.000 giao dịch gặp `RecursionError`. |

Kịch bản bắt đầu với 6 giao dịch, sau đó ghi thêm `ZP007` trước khi chọn chức năng 3. Theo yêu cầu thêm 20.000 giao dịch, tổng là 7 + 20.000 = 20.007. Bộ kiểm tra chờ 20.006 ở cả dòng xác nhận và dòng số dư. Bản tham khảo giữ giao dịch đã ghi và giữ nguyên tệp kiểm tra của giảng viên.
