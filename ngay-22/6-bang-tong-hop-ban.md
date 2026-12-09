# 6 · Bảng tổng hợp ngắn của cả bàn

- Bàn số: 3
- Thành viên và ngành: Nguyễn Đức Hiếu — Y tế / symptom checker / health assistant; Vũ Đức Minh — Content creator

## A · Tổng hợp theo ngành

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Content creator (Vũ Đức Minh) | Trung bình trong quy trình thông thường; có thể lên Cao nếu nội dung sai ảnh hưởng đến sức khỏe, danh tiếng cá nhân hoặc uy tín tổ chức. | Thông tin sai lệch: danh sách của Chicago Sun-Times gán sách không tồn tại cho tác giả có thật. | Chưa xác định lớp kỹ thuật. Lỗi lọt qua khâu phát hành phụ san khi chưa được ban biên tập rà soát. | Người sáng tạo hoặc biên tập viên đối chiếu với nguồn gốc và kiểm tra ngữ cảnh trước khi đăng. Khi phát hiện sai, người phụ trách sửa hoặc gỡ nội dung và đính chính công khai. |
| Y tế / symptom checker / health assistant (Nguyễn Đức Hiếu) | Cao: điểm dự báo có thể ảnh hưởng đến thời điểm đánh giá nhiễm khuẩn huyết và cơ hội được chăm sóc. | Tín hiệu nguy cơ sai có thể dẫn đến chậm đánh giá bệnh nhân hoặc tăng gánh nặng cảnh báo. | Kiểm định ghi nhận vấn đề ở hiệu năng mô hình. Vai trò của ngưỡng cảnh báo và giao diện là giả thuyết. | Bác sĩ hoặc điều dưỡng đối chiếu dấu hiệu lâm sàng và dữ liệu gốc trước khi quyết định. Nhóm chất lượng kiểm định hiệu năng theo nhóm bệnh nhân và có quyền điều chỉnh ngưỡng hoặc dừng mô hình. |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Trong hai case này, y tế có mức rủi ro cao hơn vì điểm dự báo có thể ảnh hưởng đến việc đánh giá bệnh nhân cần chăm sóc sớm. Ở case sáng tạo nội dung, tổn hại ghi nhận tập trung vào thông tin xuất bản và uy tín. | [Epic Sepsis Model](https://github.com/Hie24/K5-Track1-Day22-2A202603772-NguyenDucHieu-AI-Ethics-Safety-Responsible-AI-Law/blob/main/ngay-22/3-case-1.md) (Hiếu — Y tế); [Chicago Sun-Times](./3-case-1.md) (Minh — Content creator). |
| Harm nào hay lặp lại? | Điểm chung là người tiếp nhận có thể đánh giá sai khi dựa vào đầu ra có vẻ đáng tin: nhân viên y tế có thể bỏ sót ca cần chú ý, còn độc giả có thể tin một tựa sách hư cấu là tác phẩm thật. | Epic Sepsis Model (Hiếu — Y tế); Chicago Sun-Times (Minh — Content creator). |
| Layer nào hay bắt đầu lỗi? | Hai case chưa cho thấy một lớp lỗi chung. Kiểm định Epic ghi nhận vấn đề ở hiệu năng mô hình; với Chicago Sun-Times, khâu được xác định là phát hành phụ san mà chưa qua rà soát biên tập. | Epic Sepsis Model (Hiếu — Y tế); Chicago Sun-Times (Minh — Content creator). |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Y tế cần kiểm tra chặt hơn trước quyết định chăm sóc vì chậm đánh giá có thể ảnh hưởng sức khỏe. Với sáng tạo nội dung, người phụ trách cần kiểm chứng trước khi đăng và đính chính công khai khi phát hiện sai. | Epic Sepsis Model (Hiếu — Y tế); Chicago Sun-Times (Minh — Content creator). |
