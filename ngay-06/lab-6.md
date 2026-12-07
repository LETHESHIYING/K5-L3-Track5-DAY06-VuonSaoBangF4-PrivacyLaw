# Lab 6 · Ghi kết quả · Nhóm VuonSaoBangF4

> Ghi đúng kết quả máy in ra. Bản nháp AI soạn; nhóm tự điền các chỗ còn trống rồi chạy `python3 -m labkit`.

## Chu trình 1 · Cơ sở pháp lý

- Việc nhóm cãi nhau lâu nhất (mã H), và kết luận sau khi chữa: …
- Một việc cùng dữ liệu nhưng khác mục đích thì khác kết luận (nêu cặp mã): H1 và H5. Dùng dữ liệu chuyến đi để ghép tài xế, tính cước là `DUOC` (`THOA_THUAN`); bán lịch sử chuyến cho công ty bảo hiểm là `KHONG` (`KHONG_CO`).
- Màn hình đồng ý duy nhất hợp lệ, và điều kiện hỏng của màn hình C: màn hình B. Màn hình C hỏng điều kiện tự nguyện: không đồng ý thì không nhận được chuyến.

## Chu trình 2 · Yêu cầu của chủ thể

Máy xét trễ hạn tính đến 08/12/2026.

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Nhóm có đồng ý không |
|---|---|---|---|
| Y02 (xóa) | 05/12 (30 ngày) | phản hồi trễ 3 ngày | … |
| Y05 (phản đối dùng để huấn luyện) | 12/12 (15 ngày) | phản hồi trễ 1 ngày; CHƯA XONG · còn 4 ngày | … |
| Y06 (rút đồng ý tiếp thị) | 23/12 (20 ngày) | CHƯA PHẢN HỒI · TRỄ; CHƯA XONG · còn 15 ngày | … |
| Y08 (xóa) | 30/12 (30 ngày) | CHƯA XONG · còn 22 ngày | … |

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
| P1, P2: `THOA_THUAN` | Luật 91/2025/QH15 Điều 19.1.d (theo bàn giao vai A); phần áp dụng là suy luận | Chưa đối chiếu văn bản gốc, chờ Pháp chế |
| P3, P4, P5: `KHONG_CO` | Suy luận: `du-lieu/mo-ta-tinh-nang.md` không cho thấy căn cứ | Chờ nhóm và Pháp chế |
| Kết luận `DUNG`, các điều kiện, đề xuất tần suất quét, thời hạn lưu, hạn 24 giờ cho FaceCheck | Suy luận | Chờ nhóm quyết định |
| Hạn trả lời yêu cầu: 2 ngày làm việc; 15/20 ngày; xóa 20/30 ngày | Nghị định 356/2025 Điều 5; `scripts/kiem_yeu_cau.py` | Khớp script và bài bình luận trên web, chưa đọc văn bản gốc |
| Báo tài xế trong 72 giờ; Mẫu số 08 | Nghị định 356/2025 Điều 28–29 | Khớp kết quả tìm kiếm dẫn Công báo, nhóm cần đọc lại |
| Lưu hồ sơ vi phạm 5 năm | Nghị định 356/2025 Điều 29 | Chỉ thấy ở nguồn thứ cấp, chưa chắc |
| Rủi ro R1–R10 trong `rui-ro.csv` | Bàn giao của vai C | Vai C xác nhận phần nào do AI gợi ý |

**Kết luận:** DUNG
