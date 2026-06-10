# Quality report — Lab Day 10 (nhóm)

**run_id:** `2026-06-10T07-40Z`  
**Ngày:** 10/06/2026

---

## 1. Tóm tắt số liệu

| Chỉ số | Trước (Inject Bad) | Sau (Fix) | Ghi chú |
|--------|-------|-----|---------|
| raw_records | 247 | 247 | Dữ liệu gốc không đổi |
| cleaned_records | 46 | 39 | Số chunk sạch giảm do lọc junk text "Nội dung không rõ ràng" |
| quarantine_records | 201 | 208 | Quarantine tăng do lọc thêm junk text và giữ lại các chunk hợp lệ `access_control_sop` |
| Expectation halt? | Có (violations=3) | Không (violations=0) | Đã pass toàn bộ expectation checks |

---

## 2. Before / after retrieval (bắt buộc)

> Đính kèm 2 file: 
> - [after_inject_bad.csv](../../artifacts/eval/after_inject_bad.csv)
> - [after_fix_eval.csv](../../artifacts/eval/after_fix_eval.csv)

**Câu hỏi then chốt:** refund window (`q_refund_window`)  
**Trước (Inject Bad):** Trả lời sai do không được apply fix "14 ngày -> 7 ngày". `contains_expected: False`, `hits_forbidden: True` do vẫn còn "14 ngày làm việc".
```csv
q_refund_window,policy_refund_v4,False,True,True,"Yêu cầu hoàn tiền được chấp nhận trong vòng 14 ngày làm việc kể từ xác nhận đơn."
```

**Sau (Fix):** Trả lời đúng 7 ngày làm việc. `contains_expected: True`, `hits_forbidden: False`.
```csv
q_refund_window,policy_refund_v4,True,False,True,"Yêu cầu hoàn tiền được chấp nhận trong vòng 7 ngày làm việc kể từ xác nhận đơn. [cleaned: stale_refund_window]"
```

**Merit (khuyến nghị):** versioning HR — `q_leave_version` (`contains_expected`, `hits_forbidden`, cột `top1_doc_expected`)

**Trước (Inject Bad):** 
`contains_expected`: False, `hits_forbidden`: True (Do vẫn chứa "10 ngày phép năm").
```csv
q_leave_version,hr_leave_policy,False,True,True,"Nhân viên dưới 3 năm kinh nghiệm được 10 ngày phép năm (bản HR 2025)."
```

**Sau (Fix):**
`contains_expected`: True, `hits_forbidden`: False (Đã được đổi thành "12 ngày phép năm").
```csv
q_leave_version,hr_leave_policy,True,False,True,"Nhân viên dưới 3 năm kinh nghiệm được 12 ngày phép năm (bản HR 2025). [cleaned: stale_hr_leave_days]"
```

---

## 3. Freshness & monitor

Kết quả `freshness_check` (FAIL) với thông báo `"reason": "freshness_sla_exceeded"`. 
**Giải thích:** Do SLA đặt là 24 giờ, nhưng `latest_exported_at` của tệp CSV là `2026-04-11` (hơn 1400 giờ so với thời điểm chạy pipeline tháng 06/2026). Để sửa lỗi này cần chỉnh SLA freshness hoặc lấy dữ liệu export mới hơn.

---

## 4. Corruption inject (Sprint 3)

Trong Sprint 3, chúng tôi cố ý làm hỏng dữ liệu bằng cách chạy `--no-refund-fix --skip-validate`. 
Việc này mô phỏng trường hợp dữ liệu `policy_refund_v4` không được sửa cửa sổ hoàn tiền từ 14 ngày thành 7 ngày. Khi đó, data bị **stale**, nhưng do flag `--skip-validate`, expectation fail không halt pipeline mà vẫn nhúng vào Chroma DB.
**Cách phát hiện:** Kiểm tra file `after_inject_bad.csv` thấy cột `hits_forbidden=True` cho câu hỏi hoàn tiền, chứng tỏ model đã đọc phải dữ liệu hỏng.

---

## 5. Hạn chế & việc chưa làm

- Chưa triển khai Great Expectations để sinh Data Docs tự động.
- Pipeline freshness còn đang fail do file CSV cũ, cần cơ chế auto-update CSV mock.
