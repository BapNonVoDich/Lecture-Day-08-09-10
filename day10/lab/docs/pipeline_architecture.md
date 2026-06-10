# Kiến trúc pipeline — Lab Day 10

**Nhóm:** Antigravity AI  
**Cập nhật:** 10/06/2026

---

## 1. Sơ đồ luồng

```mermaid
graph TD
    A[Raw Export CSV] --> B[Ingest & Check Freshness]
    B --> C[Transform / Clean]
    C -->|Bị lỗi| D[Quarantine CSV]
    C -->|Pass rules| E[Cleaned CSV]
    E --> F[Validate Expectations]
    F -->|Halt| G[Dừng Pipeline]
    F -->|Pass| H[Embed Chroma DB]
    H --> I[Update Index Snapshot & Prune]
    I --> J[Serving API / Agents]
    
    %% Monitoring artifacts
    K[Manifest JSON] -.-> B
    K -.-> C
    K -.-> F
```

---

## 2. Ranh giới trách nhiệm

| Thành phần | Input | Output | Owner nhóm |
|------------|-------|--------|--------------|
| Ingest | `data/raw/*.csv` | `List[Dict]` + `raw_records` | Nguyễn Huy Bảo |
| Transform | `List[Dict]` | `cleaned.csv`, `quarantine.csv` | Nguyễn Huy Bảo |
| Quality | `cleaned.csv` | `ExpectationResult`, `halt?` | Nguyễn Huy Bảo |
| Embed | `cleaned.csv` | `Chroma DB`, `manifest.json` | Nguyễn Huy Bảo |
| Monitor | `manifest.json`| `Freshness Check Status` | Nguyễn Huy Bảo |

---

## 3. Idempotency & rerun

**Chiến lược Idempotency:**
- Vector database hỗ trợ idempotent thông qua method `col.upsert(ids, documents, metadatas)`. 
- `chunk_id` được thiết kế ổn định (stable hash từ `doc_id + seq + text`). Nếu chạy lại (rerun) trên cùng dữ liệu đã clean, Chroma sẽ upsert (ghi đè) mà không sinh ra duplicate vector.
- **Index snapshot:** Pipeline có bước xoá (`col.delete()`) các vector id cũ không còn xuất hiện trong lần chạy `cleaned.csv` hiện tại. Điều này dọn dẹp các "mồi cũ" làm ảnh hưởng kết quả truy xuất top-k.

---

## 4. Liên hệ Day 09

**Phục vụ Multi-Agent:**
Pipeline này hoàn thiện lớp dữ liệu bên dưới (Data Layer) cho Multi-agent Orchestrator của Day 09.
Thay vì cung cấp `data/docs/` thô sơ cho agent tự chunk, pipeline cung cấp một `Chroma Collection` (`day10_kb`) sạch sẽ. Agent Day 09 chỉ việc trỏ retriever vào collection này và yên tâm dữ liệu đã được lọc bỏ obsolete policy, không còn junk text, và có chất lượng cao nhất.

---

## 5. Rủi ro đã biết

- Pipeline phụ thuộc vào export file tĩnh (CSV), chưa kết nối auto-sync qua API của các hệ thống.
- Hardcode rule replace string (như thay `Escalation P1:` thành `Ticket P1 Escalation:`) chỉ giải quyết được sự cố cục bộ. Cần giải pháp embedding meta-data thông minh hơn.
