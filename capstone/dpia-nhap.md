# Capstone · Bản nháp DPIA · Nhóm Vườn Sao Băng F4 · Gợi ý điểm đến

> 35 phút trong lớp, hoàn thiện trước Ngày 7. Chọn **một** tính năng thật của CaseCo trong catalog của nhóm (không phải FaceCheck, SafeScore). Dùng đúng sáu bước của Lab 6.
> Lưu ý xác minh: bản nháp này xây dựng theo kịch bản thống nhất của nhóm về tính năng "Gợi ý điểm đến" (tương ứng `tap_huan_luyen_goi_y` trong `du-lieu/he-thong.csv`), đồng bộ chức danh Owner và phân loại với RACI Ngày 2 và mục Phân loại Ngày 5 trong `capstone/van-hanh/charter-v0.md`.

## 1 · Mô tả

- **Tính năng:** Gợi ý điểm đến dựa trên lịch sử chuyến đi và vị trí đã được phép sử dụng (tương ứng hệ thống `tap_huan_luyen_goi_y` trong `du-lieu/he-thong.csv`).
- **Bên kiểm soát:** CaseCo (theo giả định của bài).
- **Bên xử lý, bên thứ ba:** Chưa xác minh nhà cung cấp hạ tầng hoặc dịch vụ vận hành mô hình gợi ý; cần rà soát hợp đồng thực tế và Data Catalog Ngày 3 trước khi triển khai.
- **Phạm vi:** Số lượng khách bị ảnh hưởng và lịch chạy mô hình chưa được đặc tả cung cấp; không sử dụng dữ liệu cá nhân thật để thử nghiệm.

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| Ứng dụng đặt xe (`app_dat_xe`) | Kho phân tích (`kho_phan_tich`) | `khach_id`; `lich_su_chuyen`; `vi_tri` (ETL hằng đêm theo `du-lieu/lineage.csv`) | VN (theo `du-lieu/he-thong.csv`) | CaseCo |
| Kho phân tích (`kho_phan_tich`) | Tập huấn luyện gợi ý (`tap_huan_luyen_goi_y`) | `khach_id`; `lich_su_chuyen`; `vi_tri` (ảnh chụp dữ liệu mỗi quý theo `du-lieu/lineage.csv`) | VN (theo `du-lieu/he-thong.csv`) | CaseCo |
| Tập huấn luyện gợi ý (`tap_huan_luyen_goi_y`) | Mô hình gợi ý (`mo_hinh_goi_y`) | Tập dữ liệu đã lọc theo quyền và loại trừ khách phản đối | Chưa xác minh nơi vận hành mô hình (tạm đánh dấu cần rà soát như chuyển ra nước ngoài cho đến khi xác minh) | Chưa xác minh (CaseCo hoặc bên xử lý theo hợp đồng) |

- Nơi vận hành mô hình, các bản sao phát sinh ngoài danh mục (tương tự sự cố `file_excel_doi_tac` trong lineage), các phiên bản ảnh chụp hằng quý và vai trò pháp lý của bên cung cấp mô hình đều cần kiểm chứng thực tế trước khi đưa vào vận hành. Nếu mô hình chạy tại bên ngoài công ty, cần tuân thủ thẩm quyền duyệt chia sẻ ra ngoài theo RACI Ngày 2 và đánh giá hồ sơ chuyển dữ liệu ra nước ngoài theo Luật 91/2025 Điều 20 và Nghị định 356/2025 Điều 18 nếu máy chủ đặt ngoài Việt Nam.

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở (Điều 9 hay Điều 19) | Trường cần |
|---|---|---|
| Thực hiện chuyến đi khách yêu cầu | `THOA_THUAN` theo Luật 91/2025 Điều 19 khoản 1 điểm d (xác minh điều khoản thỏa thuận cụ thể) | Điểm đón, điểm trả, thông tin chuyến đi cần thiết cho việc ghép xe và tính cước |
| Huấn luyện và vận hành mô hình gợi ý điểm đến | `DONG_Y` riêng theo Luật 91/2025 Điều 9 nếu áp dụng và chứng minh được đủ 5 điều kiện; không suy diễn từ thỏa thuận đặt xe | Lịch sử chuyến và vị trí đã hạn chế tối thiểu theo mục đích được duyệt |

- Nếu chưa chứng minh được sự đồng ý riêng hợp lệ cho mục đích huấn luyện, phải dừng việc sử dụng dữ liệu cá nhân cho tập huấn luyện này. Cần đánh giá riêng dữ liệu đã thu trước đây và cơ chế xử lý yêu cầu phản đối dùng dữ liệu để huấn luyện (như yêu cầu `Y05` trong `du-lieu/yeu-cau-chu-the.csv`).

## 4 · Cần thiết

- **Trường thu thập mà không mục đích nào cần:** Các định danh trực tiếp (`ho_ten`, `so_dien_thoai`, `email`) không cần cho bài toán gợi ý điểm đến và không được phép đưa vào tập huấn luyện. Theo phân loại Ngày 5 trong `capstone/van-hanh/charter-v0.md`, `chuyen_di.lich_su_chuyen` thuộc lớp **MAT** (đang chờ Pháp chế xác nhận mức dữ liệu cá nhân nhạy cảm) nên khi đưa sang phân tích/huấn luyện mô hình chỉ được cấp ở mức `TONG_HOP` hoặc `TOKEN`, không cấp bản `DAY_DU`. Với `khach_id` và tọa độ vị trí chi tiết trong `tap_huan_luyen_goi_y`, Owner phải đánh giá tính cần thiết từng trường và ghi kết quả thử nghiệm trước khi duyệt dùng.
- **Cách ít xâm phạm hơn đã cân nhắc:** Gợi ý dựa trên cụm địa điểm/khu vực tổng hợp thay vì tọa độ chính xác của từng cá nhân; áp dụng token hóa hoặc khái quát hóa dữ liệu vị trí trước huấn luyện; hoặc tính toán gợi ý cục bộ trên thiết bị người dùng để không phải tập trung lịch sử chuyến chi tiết về máy chủ. Cần đo lường cân đối giữa độ hữu ích và mức độ rủi ro trước khi lựa chọn.

## 5 · Rủi ro cho người có dữ liệu

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---:|---:|---|---|---:|
| Lộ lịch sử vị trí và thói quen di chuyển trong tập huấn luyện | 3 | 3 | Áp dụng kiểm soát lớp MAT theo Charter Ngày 5: phân quyền cần biết, mã hóa khi lưu/truyền, chỉ cấp bản `TOKEN`/`TONG_HOP` (khóa do Trưởng phòng An ninh thông tin giữ trong secrets vault), chặn xuất tệp rời và rà soát nhật ký truy cập | Trưởng khối Vận hành (Giám đốc vận hành) | 3 |
| Dùng dữ liệu lịch sử chuyến cho huấn luyện ngoài mục đích đã chứng minh căn cứ | 2 | 3 | Tách riêng mục đích, kiểm tra trạng thái đồng ý hợp lệ trước khi đưa vào tập huấn luyện và dừng sử dụng khi chưa đủ căn cứ | Trưởng khối Vận hành (Giám đốc vận hành) | 3 |
| Dữ liệu của khách đã phản đối (như `Y05`) vẫn tồn lưu trong các ảnh chụp quý trước hoặc mô hình đã huấn luyện | 2 | 3 | Truy vết các phiên bản tập huấn luyện theo lineage, loại bỏ dữ liệu phản đối khỏi tập huấn luyện, đánh giá phương án huấn luyện lại và lưu quyết định từng trường hợp | Trưởng khối Vận hành (Giám đốc vận hành) | 3 |
| Suy đoán địa điểm nhạy cảm (y tế, tôn giáo, nơi cư trú riêng tư) từ kết quả gợi ý | 2 | 3 | Hạn chế độ chi tiết đầu vào, loại trừ nhóm địa điểm nhạy cảm, kiểm thử rò rỉ trước phát hành và cho khách tắt gợi ý dễ dàng | Trưởng khối Vận hành (Giám đốc vận hành) | 3 |
| Gợi ý sai hoặc lặp lại địa điểm ngoài ý muốn gây hiểu nhầm cho người dùng | 2 | 2 | Cho người dùng sửa, xóa lịch sử gợi ý hoặc tắt tính năng; theo dõi phản hồi và kiểm tra chất lượng định kỳ | Trưởng khối Vận hành (Giám đốc vận hành) | 2 |

- Các giá trị trong cột `Điểm sau` chỉ là ước tính dự kiến nếu biện pháp thực sự được triển khai và kiểm chứng (giảm khả năng xuống mức 1 trong khi mức hại giữ nguyên). Việc loại dữ liệu của một cá nhân khỏi mô hình đã huấn luyện không thể khẳng định là tự động; cần đánh giá kỹ thuật và pháp lý theo kiến trúc mô hình thực tế.

## 6 · Kết luận

- **Kết luận:** `DUNG` đối với việc huấn luyện hoặc sử dụng dữ liệu cá nhân cho tính năng gợi ý điểm đến ở cấu hình hiện tại. Chỉ trình hội đồng xem xét lại khi đã chứng minh được căn cứ đồng ý riêng hợp lệ theo Điều 9 Luật 91/2025, xác minh nơi vận hành mô hình và bên xử lý, hoàn thiện quy trình xử lý yêu cầu phản đối (`Y05`) và triển khai đầy đủ các biện pháp kiểm soát lớp `MAT` ở Mục 5.
- **Soát chéo:** Đã đối chiếu trực tiếp với `capstone/van-hanh/charter-v0.md`:
  - **RACI Ngày 2 & Phân loại Ngày 4–5:** Trùng khớp — `Trưởng khối Vận hành (Giám đốc vận hành)` là Owner nghiệp vụ (`A` trong RACI và Owner nhóm dữ liệu `chuyen_di` lớp `MAT`); `Data Engineering` chỉ giữ vai trò custodian (`R`), không đứng tên Owner; nếu dữ liệu/mô hình rời phạm vi nội bộ CaseCo thì thẩm quyền quyết định thuộc `Chủ tịch hội đồng dữ liệu` theo RACI Ngày 2.
  - **Catalog Ngày 3:** Charter kế thừa 11 dòng catalog từ repo Ngày 3 (`FTS4`); nhóm cần xác nhận lại sự khớp tên giữa `FTS4` và `Vườn Sao Băng F4`, đồng thời kiểm tra xem `tap_huan_luyen_goi_y` đã có dòng riêng trong 11 dòng catalog hay mới ghi ở bảng nguồn `chuyen_di` để bổ sung dòng catalog và cập nhật mức phân loại nếu thiếu.
- **Người ký:** Đề xuất `Trưởng khối Vận hành (Giám đốc vận hành)` phối hợp Nhân sự bảo vệ dữ liệu cá nhân (DPO), và trình `Chủ tịch hội đồng dữ liệu` phê duyệt nếu mô hình xử lý hoặc chia sẻ dữ liệu ra ngoài CaseCo (bản nháp chờ nhóm và hội đồng xác nhận thẩm quyền, chưa phải chữ ký thực tế).
