# Hồ sơ bài nộp cá nhân

## Thông tin cá nhân và nhóm

- Họ tên: **Phạm Hải Yến**.
- MHV/MSSV: **2A202601152**.
- Repo cá nhân khi nộp: `Track1_Day21_2A202601152_PhamHaiYen`.
- Nhóm: **VLearn AI Tutor — 3 thành viên**.
- Thành viên: Huỳnh Thị Hải Châu — `2A202601912`; Phạm Hải Yến —
  `2A202601152`; Tạ Thị Thu Huyền — `2A202601782`.
- Eval Pack dùng chung: [deliverables/REPORT.md](deliverables/REPORT.md) và
  [deliverables/evidence/](deliverables/evidence/README.md).

## Phân công cân bằng của nhóm

| Thành viên | Workstream sở hữu chính | Phần chung bắt buộc |
|---|---|---|
| **Huỳnh Thị Hải Châu** | Coverage/dataset và deterministic code gate | Chấm độc lập 30 rows, review chéo và chốt verdict |
| **Tạ Thị Thu Huyền** | Human baseline, rubric semantic và judge calibration | Chấm độc lập 30 rows, review chéo và chốt verdict |
| **Phạm Hải Yến** | Routing, release gate, scorecard và final report | Chấm độc lập 30 rows, review chéo và chốt verdict |

Ba workstream có cùng trách nhiệm đầu vào–đầu ra–quyết định. Mỗi người đều có raw
evidence riêng, một lane đánh giá chính và phần review chéo.

## Sơ đồ sáu phase và artifact

```mermaid
flowchart LR
  P1["P1 Coverage<br/>Input Grid + dataset-v1"] --> P2["P2 Baseline<br/>results-v1 + 3 labels + agreement"]
  P2 --> P3["P3 Formalize<br/>rubric v2 + routing map"]
  P3 --> P4["P4 Calibrate<br/>code checks + judge prompts/verdicts"]
  P4 --> P5["P5 Gate<br/>release gate + results-v3 + scorecard"]
  P5 --> P6["P6 Verdict<br/>REPORT + evidence + trace link"]
```

| Phase | Đầu vào | Đầu ra và artifact | Quyết định chính |
|---|---|---|---|
| 1. Coverage | Bài toán VLearn, corpus và rủi ro người dùng | [Input Grid trong REPORT.md](deliverables/REPORT.md#1-input-grid), [dataset-v1.jsonl](deliverables/evidence/dataset-v1.jsonl) | Dùng bốn dimension làm thay đổi behavior; giữ risk riêng; ghi rõ 30/30 input là synthetic-reviewed |
| 2. Human baseline | Dataset v1 và output Tutor | [results-v1.jsonl](deliverables/evidence/results-v1.jsonl), ba file label, [agreement-v1.txt](deliverables/evidence/agreement-v1.txt), [labels.csv](deliverables/evidence/labels.csv) | Chấm độc lập trước thảo luận; agreement 29/30 = 96%; gold 10 pass/20 fail |
| 3. Formalize & route | Disagreement và failure pattern | Rubric v2 và Routing Map trong [REPORT.md](deliverables/REPORT.md) | Mọi tiêu chí là blocker; code → LLM assist → human, expert chỉ escalation |
| 4. Scale & calibrate | Gold labels, rubric và baseline results | [code-checks-v1.txt](deliverables/evidence/code-checks-v1.txt), judge prompt/verdict và calibration trong [evidence](deliverables/evidence/README.md) | Citation deterministic giao code; judge semantic chỉ assist vì Groundedness chạm trần 86% |
| 5. Gate & scorecard | Threshold đóng băng và candidate v3 | [release-gate-v1.md](deliverables/evidence/release-gate-v1.md), [results-v3.jsonl](deliverables/evidence/results-v3.jsonl), [candidate-v3-adjudication.csv](deliverables/evidence/candidate-v3-adjudication.csv), [scorecard-v3.md](deliverables/evidence/scorecard-v3.md) | Không chọn snapshot đẹp hơn; báo cáo đúng v3 là regression run |
| 6. Verdict | Scorecard, slices, regression và trace | Mục 6–7 của [REPORT.md](deliverables/REPORT.md), [braintrust-link.md](deliverables/evidence/braintrust-link.md) | **HOLD**, không cho overall hoặc SLA che blocker quality/scope |

## Đóng góp của tôi

Tôi phụ trách workstream **Routing + release gate + scorecard/verdict**:

1. Tạo nhãn độc lập cho đủ 30 rows tại [labels-yen.csv](data/labels-yen.csv), tập
   trung các case scope, ambiguous, mixed-scope, safety và prompt injection.
2. Xây Routing Map: giao schema/citation/structure cho code; groundedness,
   follow-up/scope cho LLM assist + human; expert chỉ nhận case high-stakes chưa thống
   nhất definition of quality.
3. Đóng băng threshold trước candidate tại
   [release-gate-v1.md](deliverables/evidence/release-gate-v1.md), ghi rõ hard
   gate, quality gate và trade-off được/không được phép.
4. Tổng hợp candidate v3 theo criterion và slice, đọc regression, cost/latency và ba
   trace fail; giữ row-level rationale trong
   [candidate-v3-adjudication.csv](deliverables/evidence/candidate-v3-adjudication.csv).
5. Hoàn thiện Scorecard & Gate và Verdict; chọn **HOLD** theo threshold đã khóa, không
   chọn candidate v2 chỉ vì snapshot đó đẹp hơn v3.

## Verdict của nhóm và vì sao

Nhóm chốt **HOLD / CHƯA SHIP**. Candidate v3 đạt operational gate nhưng chỉ có
**7/30 overall pass**; quote verbatim **19/30**; groundedness **15/30**; follow-up
semantic **26/30**; critical scope **4/6**. Các quality/hard gate này đã khóa trước
khi xem candidate, nên không đủ điều kiện `SHIP WITH CONDITIONS`.

## Điều tôi sẽ mang về áp dụng cho dự án thật

Tôi sẽ chốt release threshold trước khi xem số candidate, báo cáo theo critical slice
và đọc trace regression thay vì chỉ nhìn overall pass rate. Với evaluator chưa đủ tin
cậy, tôi sẽ route nó thành LLM assist có audit định kỳ. Mỗi verdict SHIP/HOLD phải nêu
rõ evidence, điều kiện và failure cost để kết quả eval không trở thành con số trang trí.

AI Support Log cá nhân: [ai-support-log.md](ai-support-log.md).
