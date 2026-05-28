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

```
vinuni ❯ ./vinuni/bin/python -m pytest Day01-lab-assignment/tests -v
================================== test session starts ==================================
platform linux -- Python 3.14.5, pytest-9.0.3, pluggy-1.6.0 -- /home/vuvanhoc/Study/Applied_AI_Talent/vinuni/bin/python
cachedir: .pytest_cache
rootdir: /home/vuvanhoc/Study/Applied_AI_Talent
plugins: anyio-4.13.0
collected 19 items                                                                      

Day01-lab-assignment/tests/test_solution.py::TestCallOpenAI::test_latency_is_positive_float PASSED [  5%]
Day01-lab-assignment/tests/test_solution.py::TestCallOpenAI::test_returns_non_empty_string PASSED [ 10%]
Day01-lab-assignment/tests/test_solution.py::TestCallOpenAI::test_returns_tuple_of_two PASSED [ 15%]
Day01-lab-assignment/tests/test_solution.py::TestCallOpenAIMini::test_latency_is_positive_float PASSED [ 21%]
Day01-lab-assignment/tests/test_solution.py::TestCallOpenAIMini::test_returns_non_empty_string PASSED [ 26%]
Day01-lab-assignment/tests/test_solution.py::TestCallOpenAIMini::test_returns_tuple_of_two PASSED [ 31%]
Day01-lab-assignment/tests/test_solution.py::TestCompareModels::test_cost_estimate_is_non_negative PASSED [ 36%]
Day01-lab-assignment/tests/test_solution.py::TestCompareModels::test_latency_values_are_positive PASSED [ 42%]
Day01-lab-assignment/tests/test_solution.py::TestCompareModels::test_responses_are_non_empty_strings PASSED [ 47%]
Day01-lab-assignment/tests/test_solution.py::TestCompareModels::test_returns_dict_with_required_keys PASSED [ 52%]
Day01-lab-assignment/tests/test_solution.py::TestStreamingChatbot::test_exits_on_quit PASSED [ 57%]
Day01-lab-assignment/tests/test_solution.py::TestStreamingChatbot::test_function_exists_and_is_callable PASSED [ 63%]
Day01-lab-assignment/tests/test_solution.py::TestRetryWithBackoff::test_raises_after_max_retries PASSED [ 68%]
Day01-lab-assignment/tests/test_solution.py::TestRetryWithBackoff::test_retries_on_transient_exception PASSED [ 73%]
Day01-lab-assignment/tests/test_solution.py::TestRetryWithBackoff::test_succeeds_on_first_try PASSED [ 78%]
Day01-lab-assignment/tests/test_solution.py::TestBatchCompare::test_result_contains_prompt_key PASSED [ 84%]
Day01-lab-assignment/tests/test_solution.py::TestBatchCompare::test_returns_correct_length PASSED [ 89%]
Day01-lab-assignment/tests/test_solution.py::TestFormatComparisonTable::test_contains_column_headers PASSED [ 94%]
Day01-lab-assignment/tests/test_solution.py::TestFormatComparisonTable::test_returns_string PASSED [100%]

================================== 19 passed in 1.57s ===================================

```

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Ở mức temperature thấp (như 0.0), mô hình đưa ra câu trả lời mang tính đồng nhất, ngắn gọn và có độ lặp lại cao. Trái lại, khi nâng thông số này lên 0.5, 1.0 và 1.5, các phản hồi trở nên phong phú, độc đáo và giàu tính liên tưởng hơn, song đi kèm rủi ro thiếu nhất quán hoặc đi chệch khỏi chủ đề ban đầu.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Mức nhiệt độ (temperature) lý tưởng cho chatbot chăm sóc khách hàng nên duy trì từ 0.2 đến 0.4. Lựa chọn này đảm bảo thông tin phản hồi có tính chuẩn xác cao, hạn chế tối đa hiện tượng "ảo tưởng" (hallucination), mà vẫn giữ được giọng điệu tự nhiên, thân thiện khi tương tác.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Lượng token tiêu thụ trong một ngày đạt: 10.000 khách hàng × 3 lượt × 350 token/lượt = 10.500.000 token. Dựa theo đơn giá cung cấp, chi phí cho GPT-4o là 0.010 USD/1K token và GPT-4o-mini là 0.0006 USD/1K token. Như vậy, dòng GPT-4o có chi phí vận hành cao hơn GPT-4o-mini xấp xỉ 16.7 lần (0.010 / 0.0006). Tính ra, mức ngân sách cần chi trả mỗi ngày lần lượt là khoảng 105 USD nếu dùng GPT-4o và 6.3 USD nếu dùng GPT-4o-mini.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> Việc sử dụng GPT-4o hoàn toàn xứng đáng đối với các bài toán đòi hỏi tư duy logic phức tạp, chẳng hạn như biên dịch/phân tích báo cáo chuyên sâu, giải đáp các tình huống pháp lý hoặc hỗ trợ kỹ thuật cao cấp cho khách hàng VIP. Ngược lại, GPT-4o-mini sẽ là giải pháp tối ưu cho những ứng dụng có tần suất gọi lớn nhưng yêu cầu đơn giản và cần tối ưu chi phí, ví dụ như tự động phân loại hòm thư, trả lời câu hỏi thường gặp (FAQs), hoặc viết tóm tắt văn bản ngắn.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Cơ chế streaming đóng vai trò then chốt khi hệ thống cần trả về câu trả lời dài hoặc muốn tạo trải nghiệm tương tác thời gian thực tức thì cho người dùng (như chatbot trò chuyện, trợ lý lập trình, hoặc hướng dẫn giải bài tập chi tiết), giúp loại bỏ cảm giác sốt ruột nhờ việc hiển thị ký tự cuốn chiếu. Trong khi đó, phương thức non-streaming lại tỏ ra ưu việt khi kết quả đầu ra ngắn, hoặc khi ứng dụng yêu cầu thu thập toàn bộ dữ liệu phản hồi phục vụ cho các bước xử lý tiếp theo như phân tích cú pháp JSON, kiểm tra định dạng dữ liệu, ghi nhật ký hệ thống (log) và chuyển tiếp luồng công việc.


## Danh Sách Kiểm Tra Nộp Bài
- [x] Tất cả tests pass: `pytest tests/ -v`
- [x] `call_openai` đã triển khai và kiểm thử
- [x] `call_openai_mini` đã triển khai và kiểm thử
- [x] `compare_models` đã triển khai và kiểm thử
- [x] `streaming_chatbot` đã triển khai và kiểm thử
- [x] `retry_with_backoff` đã triển khai và kiểm thử
- [x] `batch_compare` đã triển khai và kiểm thử
- [x] `format_comparison_table` đã triển khai và kiểm thử
- [x] `exercises.md` đã điền đầy đủ
- [x] Sao chép bài làm vào folder `solution` và đặt tên theo quy định
