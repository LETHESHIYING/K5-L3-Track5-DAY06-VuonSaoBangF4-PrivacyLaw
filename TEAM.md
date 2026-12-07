# TEAM · Track 5 · Day 06

- **Tên nhóm** Vườn Sao Băng F4
- **Lớp** C202
- **Nhóm đọc chéo DPIA của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 6 và capstone Ngày 6 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @kienHD03 | Hoàng Đăng Kiên| 2A202603636| Vai A (pháp lý & capstone): `ngay-06/co-so-phap-ly.csv`, `ngay-06/dong-y.csv`, `capstone/dpia-nhap.md`; kiểm chéo nội dung pháp lý Charter và mục đích DPIA. |
| 2 | @emvuthosan | Đào Trường Vũ | 2A202603721 | Vai C (ẩn danh & rủi ro): `ngay-06/khai-quat.json`, `ngay-06/rui-ro.csv`; hỗ trợ rủi ro capstone, kiểm chéo luồng dữ liệu của vai B. |
| 3 | @LETHESHIYING | Lê Thế Anh | 2A202603983 | Vai B: bản đồ mục đích, luồng dữ liệu và mục bảo vệ dữ liệu cá nhân trong Charter. |
| 4 | @bngcVu |Bùi Ngọc Vũ |2A202603463 | Vai D (tích hợp & kiểm tra cuối): `ngay-06/muc-dich.csv`, `ngay-06/dpia.md`, `ngay-06/lab-6.md`, `TEAM.md`, `ket-qua/dpia-tom-tat.md`; Người chạy ở Chu trình 2, Người đọc ở Chu trình 3, Người gõ ở Lab 6. |

## Vai trong ba chu trình và Lab 6

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to đặc tả và yêu cầu, giữ giờ, đối chiếu luật trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-06/lab-6.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · cơ sở pháp lý | @kienHD03 | @LETHESHIYING | @emvuthosan |
| Chu trình 2 · yêu cầu của chủ thể | @LETHESHIYING | @emvuthosan | @bngcVu |
| Chu trình 3 · k-ẩn danh | @emvuthosan | @bngcVu | @kienHD03 |
| Lab 6 | @bngcVu | @kienHD03 | @LETHESHIYING |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @LETHESHIYING

- Việc đã làm: Hoàn thành bản đồ mục đích, luồng dữ liệu FaceCheck/SafeScore và mục bảo vệ dữ liệu cá nhân trong Charter; kiểm tra bản đồ yêu cầu và bàn giao các điểm cần nhóm xác minh.
- Điều học được: Tôi bước đầu hiểu về việc bảo vệ dữ liệu cá nhân ở góc độ quyền riêng tư, và nhận ra rằng khi xử lý hoặc sử dụng dữ liệu cần cân nhắc tác động đối với quyền riêng tư của mỗi người. Tôi vẫn cần tiếp tục học về cơ sở pháp lý, DPIA và các biện pháp bảo vệ cụ thể.

### @kienHD03

- Việc đã làm: Phân tích cơ sở pháp lý cho 8 hoạt động `H1`–`H8` trong `ngay-06/co-so-phap-ly.csv`, chấm 4 màn hình đồng ý `A`–`D` theo 5 điều kiện hợp lệ trong `ngay-06/dong-y.csv`, chạy kiểm tra đạt 0 lỗi với `kiem_co_so.py` và `kiem_dong_y.py`, và soạn bản nháp DPIA 6 bước cho tính năng Gợi ý điểm đến tại `capstone/dpia-nhap.md`.
- Điều học được: Phân biệt rõ giữa `THOA_THUAN` (Luật 91/2025 Điều 19.1.d) với `DONG_Y` (Điều 9) và 5 điều kiện đồng ý hợp lệ — đặc biệt là đồng ý bị ép ở màn hình C không có giá trị pháp lý để làm căn cứ cho FaceCheck; đồng thời nắm nguyên tắc mỗi mục đích phải có cơ sở riêng, không suy diễn quyền huấn luyện mô hình gợi ý từ thỏa thuận đặt xe và luôn ghi rõ giả định mở cần xác minh (như mã hóa `H7`, Catalog Ngày 3 và RACI Ngày 5).

### @emvuthosan

- Việc đã làm: Khái quát tuổi theo khoảng 10 năm trong `ngay-06/khai-quat.json` để bảng 12 dòng đạt k = 3 (l = 1, không bỏ dòng nào); chạy phần mở rộng 300 chuyến (tuổi khoảng 30 năm, quận gộp thành vùng, bỏ nhóm nhỏ) đạt k = 5, l = 2, bỏ 9 dòng (3,0%) rồi khôi phục cấu hình 12 dòng. Lập `ngay-06/rui-ro.csv` với 10 rủi ro cho tài xế, trong đó thêm R9 (GPS ghi cả khi không chở khách) và R10 (gửi ảnh căn cước sang Singapore mỗi ca); rủi ro còn lại cao nhất là 6 (R1 lộ sinh trắc tại nhà cung cấp, R3 quyết định tự động).
- Điều học được: Đạt k-ẩn danh chưa có nghĩa là an toàn: nhóm 30–39 · Quận 3 · Nữ có 3 người nhưng cả 3 cùng đi Bệnh viện Ung bướu (l = 1), nên biết một người thuộc nhóm là biết họ đi khám ung bướu; cần xét thêm l-đa dạng. Điểm rủi ro sau biện pháp chỉ là dự kiến khi biện pháp thật sự được làm, nên không hạ điểm cho đẹp (R1 giữ 6 vì nhà cung cấp vẫn được giữ ảnh 90 ngày).

### @bngcVu

- Việc đã làm: Kiểm tra bàn giao của vai A, B, C rồi tích hợp thành phần Lab 6; dùng trợ lý AI soạn bản nháp 5 mục đích `P1`–`P5` trong `ngay-06/muc-dich.csv` (`P1`, `P2` tạm ghi `THOA_THUAN`, chờ Pháp chế xác nhận; `P3`–`P5` ghi `KHONG_CO`), DPIA FaceCheck/SafeScore trong `ngay-06/dpia.md` và `ngay-06/lab-6.md`. Bản DPIA ghi nhận 3 chặng ra nước ngoài (1 chặng SDK chưa rõ vị trí, tạm đánh dấu), 2 trường thu thừa (danh bạ, danh sách ứng dụng), rủi ro còn lại cao nhất là 6 (`R1`, `R3`) và đề xuất kết luận `DUNG` kèm điều kiện để trình lại. Chạy `kiem_dpia.py` (không còn lỗi hình thức) và `labkit`; cập nhật phần vai D trong `TEAM.md`.
- Điều học được: Mỗi mục đích cần một căn cứ pháp lý riêng: có dữ liệu cho việc này không có nghĩa là được dùng cho việc khác, ví dụ căn cứ để chấm điểm an toàn không tự kéo sang việc xếp chuyến, thưởng phạt theo điểm đó. DPIA không chỉ là điền mẫu mà phải hỏi xem việc thu thập có thật sự cần và cân xứng không: quét mặt mỗi ca, ghi GPS cả khi không chở khách hay SDK tự thu danh bạ đều cần xem lại. Tôi cũng học được rằng script kiểm tra không báo lỗi chỉ nghĩa là đúng hình thức, không chứng minh nội dung đúng luật; gợi ý của AI phải được ghi nguồn và đối chiếu văn bản gốc, chỗ chưa chắc thì để thành câu hỏi gửi Pháp chế.
