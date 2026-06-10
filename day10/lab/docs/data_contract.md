# Data contract — Lab Day 10

> Bắt đầu từ `contracts/data_contract.yaml` — mở rộng và đồng bộ file này.

---

## 1. Nguồn dữ liệu (source map)

| Nguồn | Phương thức ingest | Failure mode chính | Metric / alert |
|-------|-------------------|-------------------|----------------|
| `policy_refund_v4` | CSV Export | Dữ liệu cũ (14 ngày làm việc) không được dọn dẹp | `no_stale_refund_window` expectation |
| `hr_leave_policy` | CSV Export | Xung đột phiên bản cũ (2025: 10 ngày vs 2026: 12 ngày) | `hr_leave_no_stale_10d_annual` expectation |
| `sla_p1_2026` | CSV Export | Thông tin SLA thiếu text context (như thiếu chữ Ticket) | Expectation semantic eval & similarity check |
| `access_control_sop` | CSV Export | Thiếu trong allowlist dẫn đến bị quarantine toàn bộ | `access_control_sop_present` expectation |

---

## 2. Schema cleaned

| Cột | Kiểu | Bắt buộc | Ghi chú |
|-----|------|----------|---------|
| chunk_id | string | Có | Tạo bởi `doc_id` + `text` + hash logic. |
| doc_id | string | Có | Phải nằm trong list `ALLOWED_DOC_IDS`. |
| chunk_text | string | Có | Đã filter junk text và replace stale logic. |
| effective_date | date | Có | Phải theo định dạng YYYY-MM-DD. |
| exported_at | datetime | Có | Giữ nguyên từ bản gốc. |

---

## 3. Quy tắc quarantine vs drop

- **Quarantine:** Những record vi phạm rule (không parse được date, doc_id lạ, junk text...) sẽ bị đẩy vào `quarantine.csv` cùng lý do (`reason`). Các data này sẽ chờ Data Engineer review định kỳ để bổ sung rule.
- **Drop:** Chúng tôi không trực tiếp "drop" dữ liệu nào ngoài việc deduplicate bằng `seen_text` set, giữ lại bản sao xuất hiện đầu tiên và quarantine các bản sao lặp lại với lỗi `duplicate_chunk_text`.
- Việc merge lại dữ liệu từ quarantine yêu cầu Quality Owner xem xét và approve code pull request cho `cleaning_rules.py`.

---

## 4. Phiên bản & canonical

- Source of truth cho policy refund là `data/docs/policy_refund_v4.txt`.
- Source of truth cho HR Leave Policy là phiên bản năm 2026, bất kỳ record nào chứa phiên bản cũ (2025) hoặc nhỏ hơn mốc `2026-01-01` sẽ bị isolate hoặc tự động sửa sang thông tin chuẩn nếu thoả điều kiện.
