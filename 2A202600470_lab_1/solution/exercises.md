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
> Khi temperature = 0.0, phản hồi rất nhất quán và chính xác, ít sáng tạo. Khi temperature tăng lên 0.5, 1.0 và 1.5, phản hồi trở nên sáng tạo hơn, đa dạng hơn, nhưng có thể kém chính xác hoặc liên quan ít hơn.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Temperature 0.0, vì cần phản hồi nhất quán, chính xác và đáng tin cậy cho hỗ trợ khách hàng, tránh những câu trả lời không phù hợp.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Tổng token: 10,000 * 3 * 350 = 10,500,000 tokens/ngày. Chi phí GPT-4o: 10.5M / 1000 * 0.010 = 105 USD. Chi phí GPT-4o-mini: 10.5M / 1000 * 0.0006 = 6.3 USD. GPT-4o đắt hơn khoảng 16.7 lần.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> Trường hợp xứng đáng: Phát triển phần mềm hoặc nghiên cứu, nơi cần phản hồi chất lượng cao, sáng tạo và chính xác. Trường hợp GPT-4o-mini tốt hơn: Chatbot đơn giản trả lời câu hỏi cơ bản, nơi chi phí thấp quan trọng hơn chất lượng cao.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất khi phản hồi dài và phức tạp, như viết bài luận hoặc giải thích chi tiết, vì nó cho phép người dùng thấy tiến trình và bắt đầu đọc ngay lập tức, cải thiện trải nghiệm. Ngược lại, non-streaming phù hợp hơn cho phản hồi ngắn gọn, như trả lời câu hỏi đóng (yes/no) hoặc lệnh đơn giản, nơi thời gian chờ đợi ngắn và không cần hiển thị từng phần.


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
