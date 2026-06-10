# Báo Cáo Nhóm — Lab Day 10: Data Pipeline & Data Observability

**Tên nhóm:** Antigravity AI
**Thành viên:**
| Tên | Vai trò (Day 10) | Email |
|-----|------------------|-------|
| Nguyễn Huy Bảo | Ingestion / Raw Owner | huybao1475963@gmail.com |
| Nguyễn Huy Bảo | Cleaning & Quality Owner | huybao1475963@gmail.com |
| Nguyễn Huy Bảo | Embed & Idempotency Owner | huybao1475963@gmail.com |
| Nguyễn Huy Bảo | Monitoring / Docs Owner | huybao1475963@gmail.com |

**Ngày nộp:** 10/06/2026  
**Repo:** local

---

## 1. Pipeline tổng quan

**Tóm tắt luồng:**
Nguồn raw là file export dạng CSV từ nhiều hệ thống (`policy_export_dirty.csv`).
Pipeline trải qua các bước:
1. Ingest: Load CSV.
2. Clean: Lọc allowlist, fix stale HR days, sửa stale refund days, quarantine junk text, và context enhancement.
3. Validate: Chạy các `expectations.py`. Nếu có exception severity=halt, pipeline dừng lại (exit 2).
4. Embed: Upsert lên Chroma DB theo `chunk_id` (idempotent), đồng thời xoá các vector cũ không còn xuất hiện trong clean output (để duy trì snapshot sạch).

`run_id` lấy từ log tại `artifacts/manifests/manifest_2026-06-10T07-40Z.json`.

**Lệnh chạy một dòng (copy từ README thực tế của nhóm):**
```bash
python etl_pipeline.py run
```

---

## 2. Cleaning & expectation

Baseline đã có allowlist, chuẩn hoá ngày, HR stale, refund. Nhóm bổ sung thêm 3 rule mới và 2 expectation mới.

### 2a. Bảng metric_impact

| Rule / Expectation mới (tên ngắn) | Trước (số liệu) | Sau / khi inject (số liệu) | Chứng cứ (log / CSV / commit) |
|-----------------------------------|------------------|-----------------------------|-------------------------------|
| **Rule 1:** Allowlist `access_control_sop` | Quarantine 117 records | Quarantine giảm xuống 109 | `unknown_doc_id` giảm 8 records. |
| **Rule 2:** Replace stale HR days | Expectation `hr_leave` FAIL (2) | Expectation OK (0 violations) | `cleaned_2026...csv` chứa 12 ngày phép. |
| **Rule 3:** Quarantine `Nội dung không rõ ràng` | Cleaned records: 46 | Cleaned records: 39 | Quarantine records tăng do loại bỏ 7 junk text. |
| **Rule 4:** Context SLA Enhancement | Cosine similarity: 0.57 | Cosine similarity: 0.76 | Eval Q6 đổi từ FAIL sang OK. |

**Ví dụ 1 lần expectation fail và cách xử lý:**
Khi chạy lần đầu, expectation `hr_leave_no_stale_10d_annual` FAIL (violations=2) dẫn đến `PIPELINE_HALT`. Tôi đã thêm logic trong `cleaning_rules.py` để replace "10 ngày phép năm" thành "12 ngày phép năm", giải quyết triệt để lỗi này.

---

## 3. Before / after ảnh hưởng retrieval hoặc agent

**Kịch bản inject:**
Cố ý làm hỏng dữ liệu bằng cách chạy `python etl_pipeline.py run --run-id inject-bad --no-refund-fix --skip-validate`. Khi đó, các chunk policy cũ vẫn còn chữ "14 ngày làm việc" và không bị pipeline fix. Nhờ cờ `--skip-validate`, dữ liệu bẩn này vẫn được nhúng vào Chroma DB.

**Kết quả định lượng:**
- **Trước fix (Inject):** File `after_inject_bad.csv` cho thấy câu hỏi về hoàn tiền bị `hits_forbidden=True`. Retrieval agent đã bốc trúng thông tin sai lệch "14 ngày".
- **Sau fix (Chuẩn):** File `after_fix_eval.csv` cho thấy câu hỏi hoàn tiền trả về `hits_forbidden=False` và `contains_expected=True`. 

---

## 4. Freshness & monitoring

Freshness check FAIL (`"reason": "freshness_sla_exceeded"`).
SLA được định nghĩa qua biến môi trường (24h). Do data raw được export từ tháng 4/2026, trong khi pipeline chạy vào tháng 6/2026, độ trễ age_hours > 1400h. Báo cáo này cảnh báo cho đội nguồn cần sớm cung cấp data dump mới hơn.

---

## 5. Liên hệ Day 09

Dữ liệu sau khi embed bởi pipeline này hoàn toàn có thể phục vụ lại cho **Multi-agent Day 09**. Bằng cách trỏ agent của Day 09 vào cùng một thư mục `chroma_db` và collection `day10_kb`, các sub-agent (HR, IT, Policy) sẽ lập tức có khả năng truy xuất các dữ liệu đã được làm sạch, không còn nỗi lo về stale version hay thông tin mâu thuẫn.

---

## 6. Rủi ro còn lại & việc chưa làm

- Dữ liệu export thiếu timestamp tin cậy, freshness check phải dùng `exported_at` do các source systems cung cấp (vốn dĩ có thể bị làm giả hoặc sai).
- Rerun idempotency tốt (dựa trên deterministic hash), nhưng việc hardcode các thay thế chuỗi (`replace()`) khó scale khi nội dung thay đổi cấu trúc.
