Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Nhập tiền gửi và lãi suất | Tiền gửi (int, 1.000.000 đến 10.000.000.000); Lãi suất (int điểm cơ bản, 0 đến 20%/năm, tối đa 2 số thập phân) | Đã lưu: gửi <tiền>, lãi <x.xx>%/năm. | Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000 hoặc Lỗi: Lãi suất phải từ 0 đến 20 (%/năm), tối đa 2 chữ số thập phân |
| 2. Số dư sau n tháng | Số tháng (int, 1 đến 600) | Sau <n> tháng: <tiền> | Chưa nhập chức năng 1: Chưa nhập tiền gửi và lãi suất (chức năng 1). Nhập sai: Lỗi: Số tháng phải là số nguyên từ 1 đến 600 |
| 3. Số tháng để đạt mục tiêu | Số tiền mục tiêu (int, 1.000.000 đến 10.000.000.000) | Cần <k> tháng để đạt <tiền>. (0 nếu mục tiêu <= tiền gửi) | Chưa nhập chức năng 1: Chưa nhập tiền gửi và lãi suất (chức năng 1). Sai tiền: Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000. Lãi 1 tháng = 0: Lỗi: Số dư không tăng, không bao giờ đạt mục tiêu. Quá 600 tháng: Lỗi: Cần hơn 600 tháng để đạt mục tiêu |
| 4. Bảng số dư cuối mỗi năm | Số năm (int, 1 đến 50) | Từng dòng: Năm <i>: <tiền> | Chưa nhập chức năng 1: Chưa nhập tiền gửi và lãi suất (chức năng 1). Nhập sai: Lỗi: Số năm phải là số nguyên từ 1 đến 50 |
| 5. Thoát & Menu sai | Lựa chọn menu (str, 1 đến 5) | Cảm ơn quý khách đã sử dụng dịch vụ Techcombank! | Nhập ngoài 1 đến 5: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

2. Luồng chương trình

1. Khởi tạo principal = None, rate_bp = None.
2. Lặp vô hạn: gọi show_menu(), đọc lựa chọn từ người dùng.
3. Nếu chọn 5: in lời chào kết thúc và break.
4. Trong khối try ... except ValueError:
   Chọn 1: kiểm tra bằng parse_money và parse_rate, cập nhật principal, rate_bp rồi in xác nhận.
   Chọn 2, 3, 4: nếu chưa nhập principal hoặc rate_bp thì báo nhập chức năng 1 và continue. Nếu đã có dữ liệu:
     Chọn 2: đọc số tháng (1 đến 600), gọi balance_after và in số dư.
     Chọn 3: đọc mục tiêu bằng parse_money, gọi months_to_reach và in số tháng.
     Chọn 4: đọc số năm (1 đến 50), gọi yearly_table và in từng năm.
   Chọn khác: in thông báo lựa chọn không hợp lệ.
5. Khi bắt được ValueError: in Lỗi: <thông báo> và quay lại đầu vòng lặp.

3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| balance_after | months <= 0: trả về principal | Tính monthly_interest = principal * rate_bp // 120000, gọi balance_after(principal + monthly_interest, rate_bp, months - 1) | months giảm 1 sau mỗi lần gọi nên chắc chắn về <= 0 sau đúng months bước |
| months_to_reach | 1. principal >= target: trả về months. 2. months >= 600: báo ValueError(Cần hơn 600 tháng để đạt mục tiêu). 3. monthly_interest == 0: báo ValueError(Số dư không tăng, không bao giờ đạt mục tiêu) | Gọi months_to_reach(principal + monthly_interest, rate_bp, target, months + 1) | Lãi bằng 0 thì ném lỗi dừng ngay; lãi >= 1 thì số dư tăng dần và months tăng 1 mỗi bước nên chắc chắn chạm target hoặc ngưỡng 600 |
| yearly_table | years <= 0: trả về [] | Lấy previous_years = yearly_table(principal, rate_bp, years - 1), tính số dư sau 12 tháng từ năm trước (hoặc principal) bằng balance_after rồi nối vào cuối list | years giảm 1 sau mỗi lần gọi nên chắc chắn về 0 sau đúng years bước |

4. Độ sâu đệ quy và giới hạn 600 tháng

Số tầng gọi tối đa của months_to_reach là 601 tầng (tương ứng months chạy từ 0 đến 600). Tại tháng thứ 600, nếu chưa đạt mục tiêu, hàm ném ValueError và dừng ngay.
Python giới hạn độ sâu ngăn xếp đệ quy mặc định là 1.000 tầng. Chặn ở MAX_MONTHS = 600 giúp số tầng gọi tối đa chỉ đạt 601, tránh vượt ngưỡng ngăn xếp và ngăn lỗi RecursionError khi tiền gửi nhỏ nhưng mục tiêu quá lớn.
