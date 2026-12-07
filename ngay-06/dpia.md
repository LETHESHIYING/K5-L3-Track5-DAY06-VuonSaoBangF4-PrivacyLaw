# DPIA · FaceCheck và SafeScore · Nhóm Vườn Sao Băng F4

> Bản nháp do trợ lý AI soạn, nhóm cần duyệt. Chưa có chữ ký thật.
>
> Thứ tự các mục bám nội dung báo cáo đánh giá tác động (Mẫu số 10; Nghị định 356/2025, Điều 19 khoản 3):
> thông tin các bên → mô tả mục đích, loại dữ liệu, hoạt động xử lý, sơ đồ luồng → đánh giá tuân thủ → rủi ro, hậu quả
> → biện pháp giảm thiểu → kết luận. Hồ sơ thật gửi cơ quan chuyên trách trong 60 ngày kể từ khi bắt đầu xử lý (Luật 91, Điều 21), kèm Mẫu 02a/02b, hợp đồng xử lý dữ liệu và
> các chính sách liên quan; lab chỉ làm phần báo cáo.

## 1 · Mô tả

- Tính năng làm gì, cho ai, từ khi nào: FaceCheck quét mặt tài xế đầu mỗi ca để chặn tài khoản bị cho mượn (quý 3/2026 phát hiện 41 vụ) và tạm khóa tự động sau 2 lần không khớp. SafeScore ghi GPS, tốc độ, gia tốc để chấm điểm hằng tuần, dùng xếp chuyến, thưởng và kỷ luật. Đặc tả bản 0.9 chưa nêu ngày triển khai.
- Bên kiểm soát dữ liệu: CaseCo · Bên xử lý (nhà cung cấp): FaceCheck Pte. Ltd. (Singapore) cho việc xác thực. Việc FaceCheck dùng ảnh để cải thiện mô hình là mục đích riêng, cần xét lại vai trò theo hợp đồng. Nhà cung cấp sao lưu và SDK phân tích: chưa xác minh tên và vai trò.
- Số tài xế bị ảnh hưởng (ước lượng): đặc tả không cung cấp; phải xác minh trước khi nộp hồ sơ thật.

## 2 · Mục đích, loại dữ liệu và luồng

- Bảng mục đích ở `muc-dich.csv`, luồng ở `luong-du-lieu.csv`, sơ đồ máy sinh ở `ket-qua/dpia-tom-tat.md`.
- Dữ liệu cá nhân nhạy cảm trong luồng (chép dòng máy in) và vì sao mỗi loại là nhạy cảm: `anh_cccd, anh_khuon_mat, danh_sach_ung_dung, toa_do_gps, vector_khuon_mat` (phân loại theo `du-lieu/danh-muc-truong.csv`). Ảnh mặt và vector là sinh trắc học, dùng để nhận diện và không đổi được khi lộ. Ảnh căn cước là giấy tờ tùy thân, dễ bị dùng để mạo danh. GPS cho biết nơi ở và thói quen đi lại. Danh sách ứng dụng là dữ liệu theo dõi hành vi trên không gian mạng.

## 3 · Cần thiết và cân xứng

- Quét mặt mỗi ca có cần không, hay mỗi tuần, hay chỉ khi có dấu hiệu bất thường? Vì sao: chưa chứng minh được là cần. 41 vụ trong một quý chưa cho biết tỷ lệ trên tổng tài xế. Đề xuất thử quét ngẫu nhiên và khi có dấu hiệu bất thường (đổi thiết bị, vị trí lạ), đo số vụ phát hiện được rồi mới quyết tần suất.
- Có cần gửi `anh_cccd` sang nhà cung cấp không, hay chỉ lần đầu: chỉ lần đăng ký để tạo mẫu khuôn mặt; các ca sau so với mẫu, không gửi lại ảnh căn cước (rủi ro R10).
- GPS mỗi giây kể cả lúc không chở khách có cần không: không. Điểm an toàn chỉ cần hành vi lái trong chuyến. Đề xuất chỉ ghi trong chuyến, tính phanh và tăng tốc gấp trên điện thoại, chỉ gửi sự kiện về kho (rủi ro R9).
- Những trường máy báo "thu thừa", nhóm xử lý thế nào: `danh_ba_dien_thoai`, `danh_sach_ung_dung` do SDK bật mặc định. Tắt thu, rà SDK, yêu cầu xóa bản đã thu và lưu bằng chứng. Danh bạ còn chứa dữ liệu của người thứ ba.
- Điều khoản "nhà cung cấp dùng ảnh để cải thiện mô hình": chấp nhận, đàm phán lại hay từ chối: từ chối trong cấu hình này. Đàm phán lại để giới hạn mục đích xác thực, xóa ảnh ngay sau khi so khớp thay vì giữ 90 ngày, và cho CaseCo quyền kiểm toán.

## 4 · Chuyển ra nước ngoài

- Các chặng ra nước ngoài nhóm tìm được: (1) app tài xế → API FaceCheck tại Singapore: ảnh mặt, ảnh căn cước. (2) Kho tài xế → sao lưu vùng Singapore: tập trường cần đội hạ tầng xác nhận. (3) App → SDK phân tích: chưa rõ nơi xử lý, tạm đánh dấu nước ngoài để điều tra.
- Hồ sơ cần lập, gửi ai, hạn bao lâu: hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài (Mẫu số 09, kèm Mẫu 01a/01b; Nghị định 356/2025, Điều 18), gửi cơ quan chuyên trách của Bộ Công an (A05) trong 60 ngày kể từ ngày đầu tiên chuyển (Luật 91, Điều 20). Pháp chế cần xác nhận có ngoại lệ nào áp dụng không. Hồ sơ đánh giá tác động xử lý lập riêng (Luật 91, Điều 21; Nghị định 356, Điều 19).

## 5 · Quyền của tài xế

- Tài xế được biết những gì trước khi bật tính năng: loại dữ liệu (kể cả sinh trắc, vị trí), từng mục đích, thời điểm thu, bên nhận và nơi lưu, thời hạn, cách điểm ảnh hưởng thu nhập, quyền của họ và cách khiếu nại. Bấm đồng ý để được nhận chuyến không được coi là đồng ý tự nguyện.
- Tài xế khiếu nại điểm an toàn hoặc khóa tài khoản sai ở đâu, ai xem lại: qua ứng dụng, tổng đài hoặc văn phòng. Trưởng vận hành tài xế phân công người không tham gia quyết định ban đầu xem lại và trả lời bằng văn bản. Không khóa hay giảm chuyến chỉ dựa trên kết quả tự động.
- Thời hạn lưu ảnh, vector, GPS và việc khi hết hạn: hiện chưa có thời hạn. Đề xuất để Pháp chế và owner duyệt: ảnh quét xóa ngay sau khi so khớp, trừ ca đang khiếu nại; vector giữ trong thời gian tài xế còn hoạt động; GPS thô xóa sau khi tính điểm tuần và hết hạn khiếu nại. Con số ngày cụ thể chưa chốt. Hết hạn thì xóa ở kho, FaceCheck và sao lưu, có nhật ký xóa.
- Tài xế rút đồng ý hoặc phản đối ở đâu, CaseCo phải phản hồi và thực hiện trong bao lâu (Nghị định 356, Điều 5), và việc phải báo tới FaceCheck: qua ứng dụng hoặc tổng đài. Phản hồi trong 2 ngày làm việc. Thực hiện rút đồng ý hoặc phản đối trong 15 ngày, 20 ngày nếu bên xử lý hay bên thứ ba phải cùng làm; xóa trong 20 ngày, tương ứng 30 ngày. CaseCo chuyển yêu cầu tới FaceCheck và lấy xác nhận đã thực hiện.
- Nếu ảnh, vector hoặc GPS bị lộ: báo tài xế trong bao lâu, báo cơ quan nào theo mẫu nào, lưu hồ sơ vi phạm bao lâu, FaceCheck phải báo CaseCo thế nào (Nghị định 356, Điều 28–29): báo tài xế bị ảnh hưởng không quá 72 giờ kể từ khi phát hiện (Điều 29); báo cơ quan chuyên trách bảo vệ dữ liệu cá nhân theo Mẫu số 08 (Điều 28); lưu hồ sơ vi phạm ít nhất 5 năm kể từ khi khắc phục xong (Nghị định 356/2025, Điều 29.1.c; đã đối chiếu handout 16). Hợp đồng buộc FaceCheck báo CaseCo ngay, đề xuất trong 24 giờ, để CaseCo kịp hạn 72 giờ.

## 6 · Kết luận

**Kết luận:** DUNG

<!-- Một trong: CHAP_NHAN · CHAP_NHAN_CO_DIEU_KIEN · DUNG -->

- Điều kiện kèm theo (nếu có): dừng cấu hình hiện tại. Trình lại khi: (1) P1, P2 được Pháp chế xác nhận căn cứ; P3, P4, P5 có căn cứ hoặc bị bỏ; (2) tắt SDK thu danh bạ và danh sách ứng dụng; (3) chỉ ghi cảm biến trong chuyến; (4) sửa hợp đồng FaceCheck; (5) có thời hạn lưu và hồ sơ chuyển ra nước ngoài; (6) có người xem lại trước mọi quyết định bất lợi.
- Rủi ro còn lại cao nhất và vì sao chấp nhận được hoặc không: 6/9 ở R1 (lộ sinh trắc tại nhà cung cấp) và R3 (khóa hoặc giảm chuyến sai). Chưa chấp nhận được: mức hại vẫn là 3, và các điểm sau biện pháp chỉ là dự kiến vì chưa biện pháp nào được triển khai.
- Người ký (owner nghiệp vụ): đề xuất Trưởng vận hành tài xế, chưa ký · Nhân sự bảo vệ dữ liệu: chưa xác nhận người phụ trách · Ngày: chưa ký.
