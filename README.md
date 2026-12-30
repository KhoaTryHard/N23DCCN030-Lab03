# Bài thực hành 03 – Logical Clock Simulator

## 1. Thông tin sinh viên

- Trường: Học viện Công nghệ Bưu chính Viễn thông – Phân viện Thành phố Hồ Chí Minh
- Khoa: Công nghệ Thông tin 2
- Học phần: INT1405 – Hệ thống Phân tán
- Họ và tên: Nguyễn Đăng Khoa
- Mã sinh viên: N23DCCN030
- Lớp: D23CQCNPM01-N
- Email: n23dccn030@student.ptithcm.edu.vn

## 2. Nội dung bài tập

Mô phỏng ba tiến trình để so sánh đồng hồ Lamport và đồng hồ vector, đồng thời phát hiện các sự kiện đồng thời.

## 3. Cách thực hiện

Mỗi tiến trình chạy trên một luồng và nhận thông điệp qua hàng đợi. Khi có sự kiện nội bộ hoặc gửi, tiến trình tăng Lamport và thành phần vector của mình. Khi nhận, Lamport bằng max(đồng hồ hiện tại, dấu thời gian nhận được) + 1. Tiến trình so sánh hai vector trước khi lấy max từng thành phần rồi tăng phần tử của mình.

[Nhật ký sự kiện](evidence/events.log) · [Kết quả mẫu](evidence/summary.json)

## 4. Hướng dẫn cài đặt và chạy chương trình

Dùng Python 3.12 và thư viện chuẩn. Chạy trong PowerShell tại thư mục gốc của bài.

```powershell
py -3.12 -m logical_clock_simulator --mode demo --output-dir output-demo
```

Mở `output-demo/summary.json` để đối chiếu trạng thái cuối với từng dòng trong `output-demo/events.log`.

## 5. Kết quả thực hiện

P2 có vector [0, 0, 1] khi nhận [2, 2, 0] từ P1. Mỗi vector có ít nhất một thành phần lớn hơn vector kia nên chương trình báo một conflict. Sau khi nhận, P2 có Lamport bằng 5 và vector [2, 2, 2].

![Sáu sự kiện và lần phát hiện conflict tại P2](screenshots/clock.png)

## 6. Kiểm thử

```powershell
py -3.12 -m unittest discover -s tests -v
```

11/11 kiểm thử đạt. Các ca kiểm tra bao gồm thứ tự sự kiện và cập nhật đồng hồ khi nhận tin.
