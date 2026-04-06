# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Khi temperature tăng từ 0.0 lên 1.5, câu trả lời thường đa dạng hơn, dùng từ linh hoạt hơn và dễ xuất hiện chi tiết bất ngờ hơn. Ở mức thấp như 0.0, phản hồi ổn định và nhất quán hơn nhưng cũng khô hơn; ở mức cao như 1.5, câu trả lời sáng tạo hơn nhưng dễ lan man hoặc kém chính xác hơn.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Tôi sẽ đặt khoảng 0.2 đến 0.4, vì chatbot hỗ trợ khách hàng cần trả lời ổn định, rõ ràng và ít biến động giữa các lần hỏi giống nhau. Mức này vẫn đủ tự nhiên nhưng giảm rủi ro bịa thông tin hoặc diễn đạt quá sáng tạo.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Workload mỗi ngày là 10.000 × 3 × 350 = 10.500.000 output token. Với đơn giá trong đề, GPT-4o tốn khoảng 10.500 × 0,010 = 105 USD/ngày, còn GPT-4o-mini tốn khoảng 10.500 × 0,0006 = 6,3 USD/ngày; như vậy GPT-4o đắt hơn khoảng 16,7 lần.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> GPT-4o đáng tiền trong các tác vụ đòi hỏi chất lượng suy luận và độ chính xác cao, ví dụ trợ lý phân tích tài liệu dài, tóm tắt hợp đồng hoặc hỗ trợ ra quyết định cho nhân sự chuyên môn. GPT-4o-mini phù hợp hơn cho chatbot FAQ, phân loại yêu cầu, sinh câu trả lời ngắn hoặc các tính năng cần phục vụ lượng lớn người dùng với chi phí thấp.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất trong các trải nghiệm hội thoại trực tiếp, nơi người dùng đang chờ phản hồi dài và cần cảm giác hệ thống đang “suy nghĩ”, như chatbot hỗ trợ, trợ lý học tập hoặc copilot viết nội dung. Ngược lại, non-streaming phù hợp hơn khi ứng dụng chỉ cần kết quả hoàn chỉnh để xử lý tiếp, chẳng hạn gọi API nền, phân loại dữ liệu, sinh JSON có cấu trúc hoặc các tác vụ mà việc hiển thị từng token không đem lại lợi ích UX rõ rệt.


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
