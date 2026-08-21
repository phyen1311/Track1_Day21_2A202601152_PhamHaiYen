# AI Support Log

## Thông tin cá nhân và nhóm

- Họ tên: **Phạm Hải Yến**.
- MHV/MSSV: **2A202601152**.
- Repo cá nhân khi nộp: `Track1_Day21_2A202601152_PhamHaiYen`.
- Nhóm: **VLearn AI Tutor — 3 thành viên**.
- Thành viên: Huỳnh Thị Hải Châu — `2A202601912`; Phạm Hải Yến —
  `2A202601152`; Tạ Thị Thu Huyền — `2A202601782`.

AI được dùng để gom evidence, tính bảng và soạn nháp. Threshold, scope precedent,
human adjudication và verdict của nhóm không được giao cho AI tự quyết.

| Bước | AI đã giúp tôi ở đâu? | Tôi kiểm chứng thế nào? |
|---|---|---|
| Phase 2–3 | Gom các case ambiguous/mixed/OOS/injection để đề xuất routing | Tôi tự đọc `expected_scope`, answer và sources; chấm đủ 30 rows trong CSV riêng |
| Phase 3 | Soạn nháp Routing Map và lý do cho Code/LLM assist/Human/Expert | Tôi kiểm mỗi lane có referent và calibration evidence; tiêu chí chưa đủ tin cậy vẫn giữ human |
| Phase 5 | Tính pass rate theo criterion/slice, regression, cost và latency | Tôi recompute từ JSONL/CSV và đối chiếu `code-checks-v3.txt` trước khi ghi REPORT |
| Phase 5–6 | Gợi ý cấu trúc scorecard và tóm tắt ba trace fail | Tôi đọc raw trace `sc-20`, `sc-27`, `sc-28`; threshold giữ nguyên sau khi xem kết quả |
| Evidence | Kiểm tra danh sách file và consistency giữa scorecard/REPORT | Tôi xác nhận mọi số có raw artifact và scratch `verdicts.jsonl` lỗi không được copy |

## AI sai, hồi hộp hoặc làm mất coverage ở đâu?

- AI có thể ưu tiên candidate v2 vì 14/30 cao hơn v3 7/30. Tôi không chọn snapshot sau
  khi xem số; v3 là full rerun chính thức nên phải báo regression trung thực.
- Một bản tóm tắt chỉ nêu overall pass rate và bỏ critical scope. Tôi giữ slice
  `sc-21/22/23/24/27/28`; kết quả 4/6 làm hard gate fail.
- File root `verdicts.jsonl` có lỗi 429 và trộn criterion từng lần chạy. Tôi không đưa
  file đó vào evidence; chỉ dùng hai output sạch, riêng biệt sau code gate.
- AI từng xem việc Tutor “không đoán” ở `sc-27` là đủ pass; metadata mới yêu cầu
  `in_scope`, nên tôi giữ scope fail.

## Tôi đã tự sửa hoặc quyết định lại điều gì?

- Route evaluator theo khả năng bảo vệ bằng evidence, không mặc định giao mọi thứ cho
  LLM judge.
- Đóng băng threshold trước candidate và không nới threshold sau khi thấy số.
- Đọc slice/regression/trace trước khi viết scorecard; xác nhận 7 pass/23 fail.
- Chốt **HOLD** vì quality và hard scope gate fail, dù cost và P95 đều đạt.
