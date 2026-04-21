# Kế hoạch Thực hiện Lab 14: AI Evaluation Factory

Dựa trên yêu cầu của `README.md` và `GRADING_RUBRIC.md`, công việc được chia đều cho 3 thành viên trong nhóm nhằm tối ưu thời gian (4 tiếng) và đảm bảo các tiêu chí đánh giá Expert Level.

---

## 👨‍💻 Thành viên 1: Data Engineer (Phụ trách Retrieval & SDG)
**Mục tiêu:** Xây dựng dữ liệu đánh giá và kiểm thử phần Retrieval (10đ Dataset + 10đ Retrieval).
* **Nhiệm vụ 1 (SDG & Golden Dataset):**
  * Viết script `data/synthetic_gen.py` để tạo ra Golden Dataset với ít nhất 50 test cases chất lượng.
  * Bổ sung Ground Truth IDs của tài liệu để làm cơ sở tính Hit Rate.
  * Thiết kế các bộ test cases "Red Teaming" nhằm phá vỡ hệ thống.
* **Nhiệm vụ 2 (Retrieval Evaluation):**
  * Cài đặt logic tính toán **Hit Rate** và **MRR** cho hệ thống Vector DB/Retrieval.
  * Chứng minh và giải thích được mối liên hệ giữa Retrieval Quality và Answer Quality.

---

## 👨‍💻 Thành viên 2: AI/Backend Engineer (Phụ trách Multi-Judge & Performance)
**Mục tiêu:** Xây dựng hệ thống chấm điểm khách quan và tối ưu tốc độ chạy của Eval Pipeline (15đ Multi-Judge + 10đ Performance).
* **Nhiệm vụ 1 (Multi-Judge Consensus Engine):**
  * Tích hợp ít nhất **2 model Judge khác nhau** (ví dụ: GPT-4o và Gemini/Claude).
  * Viết logic Calibration: Tính toán hệ số đồng thuận (Agreement Rate, Cohen's Kappa) và xây dựng cơ chế xử lý xung đột điểm số tự động khi 2 Judge không đồng ý.
* **Nhiệm vụ 2 (Tối ưu Performance - Async Runner):**
  * Tối ưu hóa engine chạy đánh giá bằng kỹ thuật Asynchronous, đảm bảo hoàn thành 50 cases trong **dưới 2 phút**.
  * Cài đặt module tracking để tính toán chi tiết: **Chi phí (Cost)** và **Token usage** cho mỗi lần chạy Eval.

---

## 👨‍💻 Thành viên 3: DevOps & Data Analyst (Phụ trách Regression Gate & Phân tích lỗi)
**Mục tiêu:** Đảm bảo chất lượng qua các phiên bản và đúc kết Root Cause Analysis (10đ Regression + 5đ Failure Analysis).
* **Nhiệm vụ 1 (Regression Release Gate):**
  * Thực hiện **Delta Analysis**: So sánh hiệu năng của Agent phiên bản mới (V2) với phiên bản cũ (V1).
  * Viết logic **Auto-Gate**: Quyết định "Release" hoặc "Rollback" tự động dựa trên các ngưỡng Chất lượng, Chi phí và Tốc độ.
* **Nhiệm vụ 2 (Reporting & Root Cause Analysis):**
  * Phối hợp cùng cả nhóm thực hiện phân tích **"5 Whys"**, phân cụm lỗi (Failure Clustering) và điền đầy đủ báo cáo vào file `analysis/failure_analysis.md`.
  * Chạy `main.py` để ra kết quả cuối cùng.
  * Kiểm tra đầu ra bằng script `check_lab.py` để đảm bảo không bị trừ điểm lỗi định dạng thủ tục. Tổng hợp các file `reports/summary.json` và `reports/benchmark_results.json` để chuẩn bị nộp bài.

---

## 📝 Nhiệm vụ chung (Tất cả các thành viên)
* **Báo cáo cá nhân (Đóng góp kỹ thuật & Kiến thức):** Mỗi thành viên tự tạo và điền chi tiết vào file `analysis/reflections/reflection_[Tên_SV].md` để lấy 40 điểm cá nhân (đóng góp mã nguồn, giải thích được MRR/Kappa/Trade-offs, cách giải quyết vấn đề).
* Code review chéo và xử lý các bug phát sinh.
* Đảm bảo KHÔNG push file `.env` chứa API Key lên GitHub.
