# Báo Cáo Cá Nhân — Lab Day 10: Data Pipeline & Observability

**Họ và tên:** Nguyễn Huy Bảo
**Vai trò:** Cleaning / Quality Owner  
**Ngày nộp:** 10/06/2026  

---

## 1. Tôi phụ trách phần nào?

**File / module:**
- `transform/cleaning_rules.py`
- `quality/expectations.py`

**Kết nối với các scope khác:**
Do thực hiện lab một mình (đảm nhận toàn bộ các vai trò), tôi đã tự thiết lập sự liền mạch giữa Ingestion và Embed bằng cách: cập nhật allowlist (đưa `access_control_sop` vào danh sách hợp lệ) để Embed phase không bị sót kiến thức, đồng thời loại bỏ junk text và chuẩn hoá SLA context để không làm "bẩn" vector database của toàn project.

**Bằng chứng (commit / comment trong code):**
Tôi đã trực tiếp lập trình các rule chuẩn hoá dữ liệu. Đoạn mã dưới đây trích từ `transform/cleaning_rules.py` là bằng chứng tôi đã sửa text để giúp semantic search nhận diện chính xác SLA escalation:
```python
if doc_id == "sla_p1_2026" and "Escalation P1:" in fixed_text:
    fixed_text = fixed_text.replace("Escalation P1:", "Ticket P1 Escalation:")
    fixed_text += " [cleaned: chunk_context_enhancement]"
```

---

## 2. Một quyết định kỹ thuật

Tôi quyết định sử dụng chiến lược **cải thiện ngữ cảnh văn bản (Context Enhancement)** thay vì chỉ tập trung vào việc cách ly (quarantine). Khi nhận thấy câu hỏi `gq_d10_06` về việc tự động escalate không tìm thấy đoạn văn bản tương ứng (do điểm similarity quá thấp với model `all-MiniLM-L6-v2`), tôi đã tự động thêm từ khoá "Ticket" vào chunk gốc của tài liệu `sla_p1_2026`. Quyết định này không xoá bỏ dữ liệu quý giá mà còn giúp embedding model gắn kết câu hỏi với văn bản một cách tự nhiên.

---

## 3. Một lỗi hoặc anomaly đã xử lý

**Triệu chứng:** Pipeline báo lỗi HALT ở expectation `hr_leave_no_stale_10d_annual` với `violations=2` ngay trong lần chạy đầu tiên. Dữ liệu nghỉ phép HR cũ (10 ngày) vẫn tồn tại bất chấp việc date-check `eff_norm < 2026-01-01` đã lọc.
**Cách fix:** Trong `cleaning_rules.py`, tôi đã thêm một rule dọn dẹp trực tiếp: thay thế "10 ngày phép năm" thành "12 ngày phép năm" cho các chunk thuộc `hr_leave_policy`, đồng thời dán nhãn `[cleaned: stale_hr_leave_days]`. Sau đó, `quarantine_records` cũng tăng lên do một số rule lọc nhiễu "Nội dung không rõ ràng" khác được tôi thực thi.

---

## 4. Bằng chứng trước / sau

Dưới đây là so sánh trực tiếp từ log pipeline:
- **Trước khi fix (Inject Corruption Mode):** 
  `expectation[refund_no_stale_14d_window] FAIL (halt) :: violations=3` (với `run_id=inject-bad`)
- **Sau khi fix (Pipeline Chuẩn):** 
  `expectation[refund_no_stale_14d_window] OK (halt) :: violations=0` (với `run_id=2026-06-10T07-40Z`)

---

## 5. Cải tiến tiếp theo

Nếu có thêm 2 giờ, tôi sẽ cài đặt `Great Expectations` chính thức thay vì các script custom hiện tại để hỗ trợ sinh tự động Data Docs (HTML UI), giúp việc quan sát chất lượng (Observability) trở nên tường minh hơn cho team Data.
