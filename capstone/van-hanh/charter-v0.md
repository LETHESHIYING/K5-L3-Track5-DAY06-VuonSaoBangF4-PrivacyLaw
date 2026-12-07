# Charter quản trị dữ liệu CaseCo · v0 · Nhóm FTS4

> Charter này lớn dần qua 13 ngày. **Checkpoint 1 (Ngày 5)** chấm bốn mục: Vai trò (RACI Ngày 2), Glossary & catalog (Ngày 3), Lineage và chất lượng dữ liệu (Ngày 4), Phân loại, truy cập và vòng đời (Ngày 5). Chép ba mục đầu từ fork của các ngày trước. Các mục khác để nguyên dòng "Điền ở Ngày …".

> Nguồn kế thừa: [Charter nhóm Ngày 5 tại commit 61cc96b](https://github.com/kienHD03/K5-L3-Track5-Day05-FTS4-SecurityLifecycle/blob/61cc96bb0f2f9ec6978beaf4a4d068757a6090a3/capstone/van-hanh/charter-v0.md). Tên FTS4 và ghi chú về nguồn RACI Ngày 2/lineage Ngày 4 được giữ từ bản gốc; nhóm cần xác nhận sự tương ứng với nhóm Ngày 6. Các tệp Ngày 5 hoặc chất lượng dữ liệu được nhắc tới thuộc repository nguồn, không mặc định có trong repository này.

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

> Chép từ [Lab Ngày 2](https://github.com/aialphaproduct/K5-L3-Track5-DAY02-MRX-GovernanceCouncil/blob/main/ngay-02/lab-hoi-dong.md) (nguồn ghi tên **Nhóm 3**; nhóm cần tự xác nhận đây có phải bản dùng cho bài nhóm Ngày 5 không — xem câu hỏi ở mục Phân loại, truy cập và vòng đời).

RACI 5 quyết định (TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DPO nhân sự bảo vệ dữ liệu cá nhân · DE trưởng Data Engineering):

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
|---|---|---|---|---|---|---|---|---|
| Đổi hệ số cước theo tuyến | I | I | A | C | I | C | | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh | I | A | C | C | C | C | | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | I | C | A | | R | C | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C | | R | C | C | R |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | C | C | I | C | C | R |

Hai quyết định ví dụ đã duyệt theo hai tầng (owner quyết trong công ty; hội đồng quyết khi dữ liệu rời công ty): dùng SĐT hành khách cho SMS khuyến mãi theo tuyến lặp lại — **Chấp thuận có điều kiện**, người ký Trưởng khối Vận hành; chia sẻ danh sách khách đi sân bay cho đối tác bảo hiểm — **Từ chối** (Điều 7 khoản 6 Luật 91/2025/QH15 cấm mua, bán dữ liệu cá nhân), người ký Chủ tịch hội đồng dữ liệu.

## Glossary & catalog

> Chép từ [Charter Ngày 3](https://github.com/emvuthosan/K5-L3-Track5-DAY03-FTS4-MetadataCatalog/blob/main/capstone/van-hanh/charter-v0.md).

- Ai sở hữu chương trình catalog (chức danh): Giám đốc Dữ liệu (CDO). Steward dữ liệu giữ file catalog và glossary hằng ngày; Data Engineering chỉ là custodian của bảng, không đứng tên owner.
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): 11/11 dòng (100%) đủ cả ba, đo ngày 2026-12-02 (owner 11/11, mô tả đã duyệt 11/11, dữ liệu cá nhân 11/11).
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): đến hết 2027-03-02 (90 ngày kể từ 2026-12-02), giữ độ phủ "đủ cả ba" ở 100% trên mọi bộ dữ liệu có trong catalog, kể cả bộ dữ liệu mới thêm vào trong thời gian đó. Chỉ số chất lượng đi kèm: cộng dồn 3 lần kiểm mẫu hằng tháng (15 dòng), không quá 1 dòng bị bác, tức tỷ lệ bị bác không quá 10%.
- Quy tắc mô tả do AI viết: mở đầu bằng `[AI, chưa duyệt]`; chỉ được tính là đã có mô tả sau khi steward của bộ dữ liệu đọc, sửa và ký duyệt.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): steward đề xuất (Nháp) → trưởng khối dùng nhiều nhất góp ý (Chờ duyệt) → Giám đốc Dữ liệu (CDO) ký nếu thuật ngữ dùng cho nhiều khối hoặc vào báo cáo cho cơ quan quản lý (Đã duyệt); đổi định nghĩa thì tăng phiên bản và ghi chú số liệu đã công bố theo bản cũ.
- Nhịp rà lại catalog và glossary: mỗi tháng một lần, và ngay khi một định nghĩa hoặc cấu trúc bảng đổi.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: có thể bị đẩy lên bằng cách (1) ghi owner là chức danh cho có; (2) bỏ nhãn `[AI, chưa duyệt]` mà chưa có steward đọc; (3) ghi "Không" cho cột dữ liệu cá nhân mà không kiểm cột thật. Cách chặn: `python3 -m labkit` không tính dòng còn nhãn `[AI, chưa duyệt]` hay owner là Data Engineering/IT; mỗi tháng người ngoài nhóm steward lấy ngẫu nhiên 5 dòng đối chiếu; chỉ số độ phủ luôn được báo cùng tỷ lệ dòng bị bác khi kiểm mẫu.

## Lineage và chất lượng dữ liệu

> Chép từ Charter Ngày 4 như ghi trong [Charter nhóm Ngày 5 đã ghim commit](https://github.com/kienHD03/K5-L3-Track5-Day05-FTS4-SecurityLifecycle/blob/61cc96bb0f2f9ec6978beaf4a4d068757a6090a3/capstone/van-hanh/charter-v0.md) (nguồn ghi **Cá nhân (kế thừa FTS4)**; nhóm cần tự xác nhận đây có phải bản dùng cho bài nhóm Ngày 5 không — xem câu hỏi ở mục Phân loại, truy cập và vòng đời).

- Owner chương trình chất lượng dữ liệu (chức danh): Giám đốc Dữ liệu (CDO).
- CDE trọng yếu và số quy tắc của mỗi CDE: tổng cộng 15 quy tắc trong `capstone/chat-luong/quy-tac-cde.md` và `capstone/chat-luong/dq_rules.sql`, gồm `chuyen_di.gia_cuoc_vnd` (3 quy tắc: DQ-R01, DQ-R02, DQ-R03), `chuyen_di.trang_thai` (2: DQ-R04, DQ-R05), `chuyen_di.tai_xe_id` (2: DQ-R06, DQ-R07), `chuyen_di.kenh` (1: DQ-R08), `chuyen_di.chuyen_id` (1: DQ-R09), `chuyen_di.ket_thuc_luc` (2: DQ-R10, DQ-R11), `chuyen_di.ghi_nhan_luc` (1: DQ-R12), `thanh_toan.don_vi` (1: DQ-R13), `thanh_toan.so_tien` (1: DQ-R14), `thanh_toan.thoi_diem` (1: DQ-R15). Giám đốc vận hành là Owner của nhóm CDE `chuyen_di`; Giám đốc tài chính là Owner của nhóm CDE `thanh_toan`.
- Mức sự cố 1/2/3 và SLA khoanh vùng: theo `capstone/chat-luong/sla.csv` — Mức 1 (sai lệch báo cáo doanh thu, đối soát tiền bạc, rủi ro dừng quyết định cấp công ty): SLA 2 giờ; Mức 2 (ảnh hưởng đặc trưng mô hình tài xế hoặc sai lệch cục bộ vài dòng): SLA 8 giờ; Mức 3 (trễ ghi nhận dữ liệu hoặc sai lệch thời gian nhỏ): SLA 24 giờ.
- Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: 5 quy tắc chặn (DQ-R04, DQ-R05, DQ-R09, DQ-R13, DQ-R14) dừng bước tổng hợp vì lỗi danh mục trạng thái, nhân bản khóa chuyến hoặc sai đơn vị làm méo trực tiếp tổng doanh thu; 7 quy tắc cách ly (DQ-R01, DQ-R02, DQ-R03, DQ-R06, DQ-R08, DQ-R10, DQ-R11) tách riêng dòng bẩn để phần lớn dữ liệu sạch vẫn phục vụ báo cáo; 3 quy tắc chỉ cảnh báo (DQ-R07, DQ-R12, DQ-R15) không dừng pipeline vì có thể ánh xạ qua Golden Record hoặc chỉ cần theo dõi xu hướng.
- Lineage cột và thay đổi nguồn nguy hiểm nhất: chi tiết 27 cạnh trong `capstone/chat-luong/lineage-cot.md`. Nguy hiểm nhất: số tiền theo nghìn đồng đi qua `stg_thanh_toan.so_tien` và bị cộng như VND vào `doanh_thu_theo_kenh.doanh_thu_vnd`, làm hụt 99,9% giá trị các giao dịch đó.
- Hợp đồng với bên cung cấp: báo trước tối thiểu 14 ngày khi đổi kiểu hoặc đơn vị, theo `capstone/chat-luong/hop-dong-chat-luong.md`.
- Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): ví dụ lỗi 15 giao dịch `nghin_VND` của đối tác HK02 (hụt 1.510.488đ doanh thu kênh đối tác) — mức 1 (phòng ngừa tại cổng API) ≈500.000đ; mức 10 (sửa sau khi vào kho, điều tra + chạy lại) ≈5.000.000đ; mức 100 (để lọt tới quyết định ngân sách marketing và khiếu nại thưởng tài xế) ≈50.000.000đ.
- Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): mọi thẻ quy tắc, ngưỡng, truy vấn SQL và chuỗi 5 Whys do AI sinh chỉ là bản nháp, bắt buộc ghi rõ trường Nguồn, đối chiếu Owner với `owners.md`, kiểm chứng không báo động giả trên dữ liệu mẫu, và phải được Steward cùng Owner nghiệp vụ ký duyệt trước khi đưa vào `dq_rules.sql` hoặc đóng sự cố.
- Nhịp rà quy tắc và ngưỡng: định kỳ mỗi tháng cùng kỳ rà catalog, và đột xuất khi đổi hợp đồng dữ liệu nguồn, ra mắt khuyến mãi mới, hoặc sau mỗi sự cố chất lượng Mức 1–2.

## Phân loại, truy cập và vòng đời

- Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI), theo `ngay-05/phan-loai-truong.csv` và `ngay-05/ma-tran-truy-cap.csv`: **CONG_KHAI** (ví dụ bảng giá) — lưu/truyền/chia sẻ tự do, dán AI công cộng được; **NOI_BO** (ví dụ cờ đồng ý, doanh thu theo kênh) — chỉ dùng trong công ty, không chia sẻ ra ngoài, không dán nguyên văn vào AI công cộng nếu còn gắn với cá nhân cụ thể; **MAT** (ví dụ họ tên, SĐT, lịch sử chuyến) — chỉ nhóm cần biết, truyền mã hóa, chia sẻ nội bộ theo ma trận, **không** dán vào công cụ AI công cộng kể cả khi đã token hóa; **HAN_CHE** (ví dụ CCCD, STK, ảnh khuôn mặt, khai báo sức khỏe) — mặc định từ chối truy cập, chỉ cấp có điều kiện (ticket + trong ca), truyền mã hóa đầu-cuối, không chia sẻ ra ngoài công ty, tuyệt đối không dán vào bất kỳ công cụ AI nào ngoài hệ thống được duyệt.
- Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi) theo Nghị định 356/2025/NĐ-CP: `dlcn=co_ban` (Điều 3) khớp chủ yếu với lớp **MAT** (họ tên, SĐT, email, ngày sinh) và một phần **NOI_BO** (cờ đồng ý, điểm đánh giá); `dlcn=nhay_cam` (Điều 4) khớp với lớp **HAN_CHE** (CCCD, ảnh CCCD, ảnh khuôn mặt, STK, khai báo sức khỏe, nội dung chat thô) và một trường hợp lớp **MAT** đang chờ Pháp chế xác nhận (`chuyen_di.lich_su_chuyen`, xem `ngay-05/phan-loai-truong.csv`); `dlcn=khong` khớp lớp **CONG_KHAI**/**NOI_BO** (giá cước, doanh thu theo kênh, bảng giá công bố).
- Ai duyệt phân loại một trường mới, và trong bao lâu: Giám đốc vận hành hoặc Giám đốc tài chính (owner nghiệp vụ của bảng chứa trường đó) duyệt phân loại, có tham vấn Pháp chế khi căn cứ điều khoản chưa chắc; mục tiêu duyệt trong 5 ngày làm việc kể từ khi trường mới được đề xuất.
- Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: kết hợp RBAC (vai trò × lớp dữ liệu quyết định mức quyền cơ bản) và ABAC (điều kiện theo thuộc tính ngữ cảnh). Ví dụ điều kiện ABAC trong [`ngay-05/ma-tran-truy-cap.csv`](https://github.com/kienHD03/K5-L3-Track5-Day05-FTS4-SecurityLifecycle/blob/61cc96bb0f2f9ec6978beaf4a4d068757a6090a3/ngay-05/ma-tran-truy-cap.csv): tổng đài viên chỉ được quyền `CHE` trên lớp HAN_CHE khi `co_ticket;trong_ca` — tức có ticket khiếu nại đang mở **và** đang trong ca làm việc, nếu thiếu một trong hai thì mặc định từ chối.
- Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: owner nghiệp vụ của bảng chứa dữ liệu Hạn chế (Giám đốc vận hành cho dữ liệu tài xế/chuyến đi, Giám đốc tài chính cho dữ liệu thanh toán) duyệt cấp quyền; theo tách nhiệm vụ đã nêu ở `ngay-05/lab-5.md` Chặng 3, người đề nghị cấp quyền phải khác người duyệt và khác người thực hiện cấp quyền kỹ thuật. Rà lại quyền mỗi quý một lần, và ngay khi nhân sự đổi vai trò hoặc nghỉ việc.
- Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: lớp HAN_CHE và MAT mã hóa khi lưu (at rest); khi hiển thị cho người không có quyền `DAY_DU`, dùng toán tử che theo [`ngay-05/chinh-sach-che.json`](https://github.com/kienHD03/K5-L3-Track5-Day05-FTS4-SecurityLifecycle/blob/61cc96bb0f2f9ec6978beaf4a4d068757a6090a3/ngay-05/chinh-sach-che.json) (`xoa`, `thay`, `che:n`, `token`); khi đưa sang phân tích/mô hình, chỉ số liệu `TONG_HOP` hoặc `TOKEN` được cấp, không cấp bản `DAY_DU` cho mục đích phân tích.
- Khóa token và khóa mã hóa do ai giữ, ở đâu: biến môi trường `CASECO_KHOA_TOKEN` và các khóa mã hóa do một vai trò tách biệt khỏi mọi người nhận dữ liệu giữ (Trưởng phòng An ninh thông tin), lưu trong kho bí mật (secrets vault) của công ty, ngoài repo mã nguồn và ngoài bản giao dữ liệu cho người phân tích.
- Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: lịch đầy đủ tại [`ngay-05/lich-luu-giu.csv`](https://github.com/kienHD03/K5-L3-Track5-Day05-FTS4-SecurityLifecycle/blob/61cc96bb0f2f9ec6978beaf4a4d068757a6090a3/ngay-05/lich-luu-giu.csv), kết quả áp dụng tại `ngay-05/lab-5.md` Chặng 4. Owner nghiệp vụ của từng tập ký lệnh xóa; bằng chứng xóa (người duyệt, ngày, tập/năm, phương thức) lưu trong nhật ký vòng đời dữ liệu nội bộ. Trưởng ban Pháp chế là người đặt và gỡ lệnh giữ pháp lý trong `du-lieu/giu_phap_ly.csv`.
- Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: với ảnh CCCD/khuôn mặt tài xế, chat hỗ trợ, ghi âm tổng đài và điểm GPS thô từ app (không có sàn luật riêng) — công ty có nghĩa vụ lưu trữ dài hơn thời hiệu khởi kiện dân sự 3 năm theo quy định hồ sơ nhân sự nào khác không, và phạm vi áp dụng sàn 12 tháng tại khoản 3 Điều 26 Nghị định 53/2022/NĐ-CP cho nhật ký đăng nhập nội bộ `log_dang_nhap` được áp dụng thế nào? Ngoài ra: nguồn RACI (Ngày 2, ghi "Nhóm 3") và nguồn Lineage (Ngày 4, ghi "Cá nhân, kế thừa FTS4") có được dùng làm nguồn chính thức cho bài nhóm Checkpoint 1 của Ngày 5 không, hay nhóm cần tự làm lại hai mục này?


## Bảo vệ dữ liệu cá nhân

> Phần Ngày 6 là bản dự thảo cho nhóm rà soát; các vai trò, điều khoản và quyết định chưa được xem là đã phê duyệt.

- **Cơ sở pháp lý theo mục đích:** xử lý cần thiết để thực hiện dịch vụ đặt xe có thể dựa vào thỏa thuận nếu các điều kiện được chứng minh (Luật 91/2025/QH15, Điều 19 khoản 1 điểm d); tiếp thị cần xem sự đồng ý riêng theo Điều 9 và bằng chứng tương ứng; lưu chứng từ kế toán thuộc diện luật quy định theo Điều 41 khoản 5 Luật Kế toán. Mỗi mục đích cần được xác minh riêng, không coi một sự đồng ý chung là đủ.
- **Đồng ý:** đề xuất cho từng mục đích, cung cấp thông tin trước khi chọn, lưu thời điểm và phiên bản nội dung, và cho phép rút qua kênh thuận tiện; kết quả đánh giá màn hình do người phụ trách pháp lý bàn giao.
- **Yêu cầu của chủ thể:** đề xuất tiếp nhận qua ứng dụng hoặc kênh hỗ trợ, xác minh phù hợp, ghi hạn và giao Trưởng chăm sóc khách hàng chịu trách nhiệm theo dõi, với vai trò cần nhóm xác nhận. Đối chiếu [bản đồ mục đích](../../ngay-06/ban-do-muc-dich.csv) và Nghị định 356/2025/NĐ-CP Điều 5 theo loại yêu cầu, điều kiện phối hợp và việc gia hạn.
- **Phạm vi bản đồ và sao lưu:** tệp bản đồ dùng một mã cơ sở cho mỗi hệ thống, không thể hiện đầy đủ cơ sở khác nhau cho từng mục đích. Cần ghi giải thích riêng, xác minh các bản sao, phối hợp với bên nhận và xử lý sao lưu khi thực hiện yêu cầu; không mặc định xóa toàn bộ dữ liệu thuộc diện bắt buộc lưu.
- **Chuyển dữ liệu:** đặc tả cho biết API FaceCheck và sao lưu kho tài xế tại Singapore. SDK bên thứ ba chưa rõ vị trí xử lý; [bảng luồng](../../ngay-06/luong-du-lieu.csv) đánh dấu nước ngoài tạm thời để kiểm tra, không khẳng định vị trí. Tình trạng hồ sơ đánh giá tác động xử lý và chuyển dữ liệu xuyên biên giới chưa có bằng chứng; xem xét Luật 91/2025/QH15 Điều 20–21 và Nghị định 356/2025/NĐ-CP Điều 18–19.
- **DPIA và rủi ro còn lại:** [DPIA FaceCheck/SafeScore](../../ngay-06/dpia.md) và bảng rủi ro do người phụ trách tổng hợp sau khi nhận bàn giao. Phương án thảo luận trong kế hoạch đề xuất dừng cấu hình hiện tại; quyết định cuối, điều kiện, điểm rủi ro còn lại và người ký chưa được nhóm xác nhận.
- **Dữ liệu chia sẻ hoặc công bố:** đề xuất đánh giá k, l, nguy cơ suy luận và mức mất thông tin theo [cấu hình khái quát](../../ngay-06/khai-quat.json); đây là phần cần đối chiếu kết quả thực tế của người phụ trách ẩn danh, không coi k-ẩn danh là bảo đảm tuyệt đối.
- **Nhân sự và sự cố:** nhóm cần xác nhận chức danh phụ trách bảo vệ dữ liệu và người nhận báo cáo vi phạm. Đối chiếu nghĩa vụ thông báo cho chủ thể đối với dữ liệu vị trí/sinh trắc và xử lý sự cố với Nghị định 356/2025/NĐ-CP Điều 28–29.
- **Dấu vết AI và nguồn:** nội dung Ngày 6 được trợ lý AI hỗ trợ soạn dựa trên dữ liệu mô phỏng, kế hoạch nhóm và văn bản pháp luật; nhóm cần đối chiếu nguồn gốc, thông tin hợp đồng và slide, đồng thời người tổng hợp ghi nguồn các nhận định do AI gợi ý trong [lab-6.md](../../ngay-06/lab-6.md) theo RULES.md.
