# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Bước 1–2: Thông tin đầu bài & Industry Risk Snapshot | Đọc hướng dẫn lab, gợi ý nội dung 4 dòng đánh giá rủi ro cho ngành Giáo dục / AI tutor bám theo tiêu chí RUBRIC và slide ngày 22 | Cung cấp thông tin cá nhân, chọn ngành Giáo dục / AI tutor, đọc lại và duyệt bảng đánh giá trong `2-industry-snapshot.md` | Chạy `python3 scripts/kiem_nop_bai.py` kiểm tra định dạng; rà soát đủ đánh giá, lý do, nhóm bị ảnh hưởng và human review |
| Bước 3a: Tìm case thực tế và nguồn gốc | Tìm kiếm web và gợi ý 5 case AI có thật trong ngành Giáo dục kèm tóm tắt và link nguồn | Tự mở trực tiếp các link trên trình duyệt để kiểm tra tính khả dụng và chọn 2 case tốt nhất | Phát hiện 1 link live-blog của *The Guardian* (case Ofqual) do AI gợi ý bị lỗi 404 nên loại bỏ; xác nhận 2 nguồn mở gốc (`vanderbilt.edu` và `frontiersin.org`) hoạt động bình thường |
| Bước 3a–3b: Brief Case & Harm Map cho Case 1 và Case 2 | Hỗ trợ điền 7 mục Brief Case và 11 trường Harm Map cho 2 case (Vanderbilt – Turnitin và Respondus Monitor – Frontiers in Education), tách rõ phần đã xác nhận / nhận định / chưa có bằng chứng và các trường giả thuyết | Tự mở 2 tab nguồn gốc trên trình duyệt, dùng `Cmd + F` đối chiếu từng con số (`1%`, `75.000`, `750`, ngày `16/08/2023`; `358`, `46/19/293`, `78%/87%/92%`, `6,07/1,91/1,19`, `4,79/1,39/0,83`, ngày `20/09/2022`) | Xác nhận tất cả số liệu và ngày đăng khớp với 2 nguồn gốc; chạy `python3 scripts/kiem_nop_bai.py` kiểm tra không còn lỗi `✗` ở mục 1–5 |
