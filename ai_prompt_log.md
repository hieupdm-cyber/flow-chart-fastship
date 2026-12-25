# Nhật ký sử dụng AI (AI Prompt Log)

* **Công cụ AI sử dụng:** Google Gemini
* **Mục đích:** Chuẩn hóa mã giả (Pseudocode), xây dựng bảng kiểm thử tĩnh (Trace Table) và luyện tập câu hỏi vấn đáp bảo vệ giải thuật FastShip.

---

## Lần 1: Tổng hợp tài liệu và chuẩn hóa Mã giả + Trace Table
* **Prompt đã gửi:** 
  > "Dựa vào hình ảnh lưu đồ và bản nháp mã giả của bài toán FastShip đính kèm, hãy tạo cho tôi một tài liệu Markdown chung bao gồm Mã giả chuẩn và Bảng Kiểm thử tĩnh (Trace Table) chứng minh tính đúng đắn của giải thuật."
* **Kết quả AI phản hồi:** 
  * AI đã đối chiếu lưu đồ và bản nháp, phát hiện và sửa các lỗi sai lệch biến (`D` thành `W` ở phần khối lượng, sửa mức phí `12k` thành `15k`, sửa lại điều kiện rẽ nhánh `VIP`).
  * Tạo bảng Trace Table gồm 6 ca kiểm thử (bao gồm trường hợp từ chối giao hàng `D > 20`, giá trị biên `D = 5, W = 2`, và các mức ưu đãi VIP).
* **Đánh giá & Điều chỉnh của sinh viên:** Kiểm tra lại toàn bộ công thức tính tiền trên Trace Table, xác nhận khớp 100% với lưu đồ gốc.

---

## Lần 2: Luyện tập trả lời câu hỏi vấn đáp
* **Prompt đã gửi:** 
  > "Dựa vào tệp Markdown của tôi, hãy giải thích ngắn gọn 3 câu hỏi vấn đáp: (1) Lý do đặt khối điều kiện ở vị trí hiện tại, (2) Luồng đi khi hàng nặng đúng 10kg, (3) Sự khác biệt giữa khối hình thoi và hình chữ nhật khi tính phụ thu."
* **Kết quả AI phản hồi:** 
  * AI giải thích nguyên tắc thoát sớm (Early Exit) với `D > 20km`, phân chia khoảng giá trị rời nhau tại mốc biên `10kg` (rẽ nhánh No -> `10k`), và phân biệt chức năng rẽ nhánh (hình thoi) với tính toán (hình chữ nhật).
* **Đánh giá & Điều chỉnh của sinh viên:** Tiếp thu ý chính để trình bày trực tiếp trong phần trả lời vấn đáp.
