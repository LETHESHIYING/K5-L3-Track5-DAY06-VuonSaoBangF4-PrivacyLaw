# Lab 6 · Ghi kết quả · Nhóm Vườn Sao Băng F4

> Ghi đúng kết quả máy in ra. Bản nháp AI soạn; nhóm tự điền các chỗ còn trống rồi chạy `python3 -m labkit`.

## Chu trình 1 · Cơ sở pháp lý

- Việc nhóm cãi nhau lâu nhất (mã H), và kết luận sau khi chữa: H7 (dùng số chuyến đã gộp theo quận, không còn từng người để điều phối xe). Nhóm tranh luận liệu dữ liệu đã gộp có còn là dữ liệu cá nhân hay không; kết luận tạm giữ `DUOC` với mã `THOA_THUAN` (cho khâu xử lý dữ liệu gốc vì script không chấp nhận tổ hợp `DUOC` và `KHONG_CO`), đồng thời ghi chú cần hỏi giảng viên cách mã hóa chính thức và chỉ coi là dữ liệu không định danh khi chứng minh được ẩn danh đúng chuẩn.
- Một việc cùng dữ liệu nhưng khác mục đích thì khác kết luận (nêu cặp mã): H1 và H5. Dùng dữ liệu chuyến đi để ghép tài xế, tính cước là `DUOC` (`THOA_THUAN`); bán lịch sử chuyến cho công ty bảo hiểm là `KHONG` (`KHONG_CO`).
- Màn hình đồng ý duy nhất hợp lệ, và điều kiện hỏng của màn hình C: màn hình B. Màn hình C hỏng điều kiện tự nguyện: không đồng ý thì không nhận được chuyến.

## Chu trình 2 · Yêu cầu của chủ thể

Máy xét trễ hạn tính đến 08/12/2026.

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Nhóm có đồng ý không |
|---|---|---|---|
| Y02 (xóa) | 05/12 (30 ngày) | phản hồi trễ 3 ngày | Đồng ý: phản hồi trễ 3 ngày làm việc và hạn xóa 30 ngày khớp trường hợp có bên xử lý/bên thứ ba (Nghị định 356/2025 Điều 5); giữ phần chứng từ bắt buộc tại `he_thong_ke_toan`, xử lý bản sao `file_excel_doi_tac` và kiểm soát xóa trên sao lưu. |
| Y05 (phản đối dùng để huấn luyện) | 12/12 (15 ngày) | phản hồi trễ 1 ngày; CHƯA XONG · còn 4 ngày | Đồng ý: hạn 15 ngày khớp yêu cầu phản đối xử lý nội bộ (`kho_phan_tich`, `tap_huan_luyen_goi_y`); cần hoàn tất trong 4 ngày còn lại và đánh giá dữ liệu đã đưa vào mô hình. |
| Y06 (rút đồng ý tiếp thị) | 23/12 (20 ngày) | CHƯA PHẢN HỒI · TRỄ; CHƯA XONG · còn 15 ngày | Đồng ý: đã quá hạn phản hồi 2 ngày làm việc nên cần phản hồi ngay cho khách và ngừng tiếp thị trong 20 ngày tại cả 4 hệ thống gồm bên xử lý/bên thứ ba (`cong_cu_sms`, `danh_sach_quang_cao`). |
| Y08 (xóa) | 30/12 (30 ngày) | CHƯA XONG · còn 22 ngày | Đồng ý: hạn 30 ngày khớp yêu cầu xóa có phối hợp bên xử lý/bên thứ ba; xử lý đủ 9 hệ thống kể cả `file_excel_doi_tac` và giữ phần chứng từ bắt buộc tại `he_thong_ke_toan` theo luật. |

- Bản sao mà lineage cho thấy nhưng bản đồ ban đầu không có: `file_excel_doi_tac` (một nhân viên xuất Excel từ kho phân tích gửi đối tác bảo hiểm, tháng 9/2026).
- Khách Y02 đòi xóa, hệ thống nào phải giữ lại và vì sao: `he_thong_ke_toan`, vì chứng từ kế toán phải lưu theo Luật Kế toán 88/2015/QH13 Điều 41 khoản 5; cần kiểm tra loại chứng từ cụ thể.

## Chu trình 3 · k-ẩn danh

- Quy tắc khái quát cho bảng 12 dòng, k và l máy in: tuổi theo khoảng 10 năm, giữ quận và giới tính; k = 3, l = 1, bỏ 0 dòng.
- Nhóm nào vẫn lộ dù đã 3-ẩn danh, vì sao: nhóm 30–39 · Quận 3 · Nữ có 3 người cùng đi Bệnh viện Ung bướu (l = 1), nên biết một người thuộc nhóm là suy ra được điểm đến.
- (Mở rộng, nếu làm) quy tắc cho tập 300 chuyến, k, l, tỷ lệ dòng bị bỏ: theo bàn giao của vai C trong `TEAM.md` (không chạy lại ở bước này): tuổi khoảng 30 năm, quận gộp thành vùng, bỏ nhóm nhỏ; k = 5, l = 2, bỏ 9 dòng (3,0%).

## Lab 6 · DPIA

- Số chặng ra nước ngoài máy tìm được: 3 (2 chặng Singapore theo đặc tả, 1 chặng SDK chưa rõ vị trí được đánh dấu tạm) · số trường thu thừa: 2 (`danh_ba_dien_thoai`, `danh_sach_ung_dung`).
- Rủi ro còn lại cao nhất sau biện pháp: 6 (R1, R3) · kết luận trong `dpia.md`: DUNG.
- Câu hỏi nhóm muốn gửi Pháp chế: (1) Điều 19 khoản 1 điểm d có đủ cho xác thực bằng sinh trắc (P1) và chấm điểm trong chuyến (P2) không, hay cần đồng ý riêng, và khi đó đồng ý có tự nguyện không? (2) Căn cứ nào có thể áp dụng cho P3, P4? (3) Chặng sao lưu và SDK có thuộc diện phải lập hồ sơ chuyển ra nước ngoài không?

## Nguồn AI và kiểm tra

- Trợ lý AI (Claude) soạn bản nháp `muc-dich.csv`, `dpia.md` và tệp này, có tham khảo bản nháp trong kế hoạch nhóm.

| Gợi ý của AI | Nguồn | Tình trạng kiểm tra |
|---|---|---|
| H1–H8 và Màn hình A–D (vai A) | Luật 91/2025/QH15 Điều 3, 7, 9, 10, 14, 19; Nghị định 356/2025 Điều 6; `docs/handouts/16-huong-dan-lab-6.md` | Đã đối chiếu handout 16 và chạy `kiem_co_so.py`, `kiem_dong_y.py` đạt 0 lỗi; riêng mã tạm `H7` cần xác nhận thêm với giảng viên |
| P1, P2: `THOA_THUAN` | Luật 91/2025/QH15 Điều 19.1.d (theo bàn giao vai A); phần áp dụng là suy luận | Đã đối chiếu handout 16; cần Pháp chế xác nhận điều khoản thỏa thuận cụ thể và phạm vi dữ liệu sinh trắc |
| P3, P4, P5: `KHONG_CO` | Suy luận: `du-lieu/mo-ta-tinh-nang.md` không cho thấy căn cứ theo Điều 9 hoặc Điều 19 | Nhóm thống nhất đánh dấu `KHONG_CO` và chờ Pháp chế xác nhận |
| Kết luận `DUNG`, các điều kiện, đề xuất tần suất quét, thời hạn lưu, hạn 24 giờ cho FaceCheck | Suy luận trên cơ sở dữ liệu bài và rủi ro còn lại 6/9 | Nhóm thống nhất đề xuất `DUNG` cho cấu hình hiện tại; chờ hội đồng dữ liệu duyệt |
| Hạn trả lời yêu cầu: 2 ngày làm việc; 15/20 ngày; xóa 20/30 ngày | Nghị định 356/2025 Điều 5; `docs/handouts/16-huong-dan-lab-6.md`; `scripts/kiem_yeu_cau.py` | Đã đối chiếu khớp handout 16 và script; kiểm tra thêm điều kiện gia hạn trong văn bản gốc |
| Báo tài xế trong 72 giờ; Mẫu số 08 | Nghị định 356/2025 Điều 28, Điều 29.1.a; `docs/handouts/16-huong-dan-lab-6.md` | Đã đối chiếu khớp handout 16 và Nghị định 356/2025 |
| Lưu hồ sơ vi phạm 5 năm | Nghị định 356/2025 Điều 29.1.c; `docs/handouts/16-huong-dan-lab-6.md` | Đã đối chiếu khớp handout 16 (Điều 29.1.c Nghị định 356/2025) |
| Rủi ro R1–R10 trong `rui-ro.csv` | Bàn giao của vai C (bổ sung R9, R10 trực tiếp từ đặc tả `du-lieu/mo-ta-tinh-nang.md`) | Đã kiểm chéo khớp với `luong-du-lieu.csv` và `dpia.md`; điểm sau biện pháp là ước tính dự kiến |

**Kết luận:** DUNG
