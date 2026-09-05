Welcome to the lift wiki!
[R2AI_Share] Model VLM nguồn mở mới ra có thể trích xuất tự động PDF thành JSON dựa trên Schema có sẵn, mô hình này cực tốt cho trích xuất các dạng form mẫu có sẵn như hoá đơn, bảng biểu, tài liệu cấu trúc phức tạp,…
Một trong những bài toán khó nhất của Document AI là trích xuất dữ liệu từ PDF, hóa đơn, hợp đồng hay báo cáo thành JSON có cấu trúc ổn định. Phần lớn các hệ thống hiện nay vẫn phải dùng prompt, parse JSON và retry nhiều lần khi kết quả bị lỗi.
Lift là model Vision 9B mới từ Datalab được thiết kế chuyên biệt cho Structured Data Extraction, với khả năng sinh JSON theo schema định nghĩa sẵn thay vì chỉ “cố gắng” trả về JSON như các LLM thông thường.
Các tính năng nổi bật:
* Model Vision-Language 9B open-weights.
* Trích xuất dữ liệu trực tiếp từ PDF và hình ảnh.
* Hỗ trợ tài liệu nhiều trang trong một lần xử lý.
* Schema-Constrained Decoding.
* Sinh JSON đúng cấu trúc theo schema.
* Hỗ trợ object, array, string và number.
* Giảm đáng kể lỗi JSON invalid.
* Hỗ trợ field nullable để hạn chế hallucination.
* Không cần OCR pipeline riêng.
* Self-host hoàn toàn.
* Tương thích vLLM và Hugging Face.
* Tối ưu cho hóa đơn, hợp đồng và tài liệu doanh nghiệp.
Ứng dụng thực tế:
* Invoice Processing.
* Contract Extraction.
* Financial Document Analysis.
* KYC và xử lý hồ sơ khách hàng.
* Enterprise RAG.
* Knowledge Base tự động.
* Document AI Workflow.
* Data Entry Automation.
Điểm đáng chú ý nhất của Lift là cơ chế Schema-Constrained Decoding. Thay vì sinh văn bản rồi mới kiểm tra JSON có hợp lệ hay không, model bị giới hạn ngay từ lúc tạo token để chỉ sinh ra dữ liệu phù hợp với schema đã định nghĩa trước.
Kết quả là các pipeline xử lý tài liệu trở nên ổn định hơn rất nhiều, giảm đáng kể lượng code validate, retry và hậu xử lý mà các đội ngũ AI Engineering thường phải xây dựng.
Đối với các doanh nghiệp đang xử lý hàng nghìn hóa đơn, hợp đồng hoặc biểu mẫu mỗi ngày, Lift là một trong những model mã nguồn mở đáng chú ý nhất vừa ra mắt trong lĩnh vực Document AI.