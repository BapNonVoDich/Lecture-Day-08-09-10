# Runbook — Lab Day 10 (incident tối giản)

---

## Symptom

User hoặc Agent phàn nàn về việc hệ thống đưa ra thông tin cũ, mâu thuẫn hoặc không chính xác.
Ví dụ: Trả lời "14 ngày làm việc" cho chính sách hoàn tiền trong khi thực tế chính sách mới là 7 ngày; hoặc trả lời "10 ngày phép" thay vì "12 ngày phép" cho nhân viên mới.

---

## Detection

- Cảnh báo từ `freshness_check` (FAIL / WARN) khi độ trễ file manifest vượt ngưỡng SLA.
- Log pipeline báo **PIPELINE_HALT** khi expectation check thất bại (VD: `expectation[hr_leave_no_stale_10d_annual] FAIL (halt)`).
- Chạy eval script `python eval_retrieval.py` thấy cột `hits_forbidden=True`.

---

## Diagnosis

| Bước | Việc làm | Kết quả mong đợi |
|------|----------|------------------|
| 1 | Kiểm tra `artifacts/manifests/*.json` | Xác nhận `latest_exported_at` có vượt SLA hay không. |
| 2 | Mở `artifacts/quarantine/*.csv` | Xem file có chứa nhiều dòng `unknown_doc_id` hoặc lỗi `missing_chunk_text` bất thường không. |
| 3 | Chạy `python eval_retrieval.py` | Kiểm tra câu hỏi grading nào bị điểm thấp hoặc dính `forbidden`. |
| 4 | Xem xét log `artifacts/logs/*.log` | Xác định expectation cụ thể nào đã khiến pipeline halt. |

---

## Mitigation

1. Tạm dừng pipeline ingestion tự động, rollback collection Chroma DB về `run_id` ổn định gần nhất.
2. Sửa file `transform/cleaning_rules.py` để vá lỗi dữ liệu (quarantine lỗi lạ hoặc tạo text replace rules).
3. Rerun pipeline bằng tay `python etl_pipeline.py run` và kiểm tra log tới khi exit code 0.
4. Chạy lại test `eval_retrieval.py` đảm bảo không còn `hits_forbidden`.

---

## Prevention

- Cập nhật Data Contract (thêm data owner và báo cáo alert SLA).
- Liên tục bổ sung luật `quality/expectations.py` với severity `halt` cho mọi dữ liệu dễ lỗi.
- Đặt Guardrail (Day 11) kiểm tra hallucination ở đầu ra, cảnh báo người dùng khi truy xuất vào source data "không rõ ràng".
