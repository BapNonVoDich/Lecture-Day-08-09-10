# Journal - Day 10 Sprint 1 Analysis

**1. Có bao nhiêu `doc_id` unique trong `data/raw/policy_export_dirty.csv`?**
Có tổng cộng 39 `doc_id` unique. Danh sách gồm:
- 8 doc_id có thể nhận dạng: `hr_leave_policy`, `policy_refund_v4`, `sla_p1_2026`, `legacy_catalog_xyz_zzz`, `data_privacy_guideline`, `it_helpdesk_faq`, `security_policy`, `access_control_sop`.
- 31 doc_id dạng rác: `invalid_doc_*`.

**2. `ALLOWED_DOC_IDS` trong `transform/cleaning_rules.py` chứa những doc_id nào?**
Baseline của `ALLOWED_DOC_IDS` chứa 4 doc_id hợp lệ:
- `policy_refund_v4`
- `sla_p1_2026`
- `it_helpdesk_faq`
- `hr_leave_policy`

**3. Có nguồn dữ liệu hợp lệ nào trong CSV bị pipeline bỏ qua (quarantine nhầm) không?**
Có, `access_control_sop` có trong export nhưng không nằm trong allowlist, dẫn đến bị đưa vào quarantine nhầm (lỗi `unknown_doc_id` với 8 record).

**4. Mở `data/grading_questions.json`, kiểm tra trường `expect_top1_doc_id` — cần những nguồn nào?**
Các nguồn cần thiết để đáp ứng grading questions:
- `policy_refund_v4`
- `sla_p1_2026`
- `it_helpdesk_faq`
- `hr_leave_policy`
- `access_control_sop` (bắt buộc phải có để lấy thông tin Level 4 Admin Access).

**5. So sánh với những gì pipeline hiện tại cho phép — thiếu nguồn nào?**
So với `ALLOWED_DOC_IDS` thì pipeline đang thiếu `access_control_sop`. Ta cần bổ sung nguồn này vào allowlist để pipeline có thể nhúng đủ kiến thức vào vector db.
