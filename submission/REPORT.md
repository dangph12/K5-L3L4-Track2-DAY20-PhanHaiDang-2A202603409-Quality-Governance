# Báo cáo công bố orders

## R1 · Chất lượng và đối soát

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Trên dữ liệu tích hợp (`results/integration.json`, `results/quality.json`), số đơn vị lỗi và action từng rule lần lượt là: **Q01** `32/4054` (`HOLD`), **Q02** `8/2000` (`HOLD`), **Q03** `9/4252` (`QUARANTINE`), **Q04** `27/4252` (`QUARANTINE`), **Q05** `162/4090` (`WARN`), và **Q06** `60/4252` (`PASS` vì đạt 98,59% ≥ 95%, kèm `late_receipt_notice = WARN`). **Q05** và **Q06** dùng `WARN` thay cho `HOLD` vì replay hợp lệ do giao nhận at-least-once hay gói đến trễ không làm sai số liệu sau khi tầng Silver đã khử trùng; nếu đổi lên `HOLD`, toàn bộ lô sẽ bị chặn công bố oan dù vẫn đối soát đúng. Gold phải đối soát theo từng nhóm `(cutoff_utc, order_date_utc, region, currency)` để phát hiện sai lệch triệt tiêu giữa các nhóm mà tổng lô không thấy được. Trong `results/gate.json` (`hold.order_diffs`), ứng viên ngây thơ bị `HOLD / GROUP_MISMATCH` và giữ con trỏ `gold-prev` vì đơn `O-1042` bị cộng lặp thành `480.000 VND` so với `240.000 VND` ở Silver (tổng ứng viên `700.000 VND` so với `460.000 VND` ở Silver).

## R2 · Nguồn đối chứng

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl`, `data/integration/payments_ledger.csv`.

Tại `results/quarantine.jsonl` (dòng 73, `rule_id = Q01`, `code = ACCURACY_MISMATCH`, `ingest_id = orders:0:816`, `raw_ref = order_events.jsonl#L817`), sự kiện `O-00141` (`source_seq = 2`, `status = paid`) có `amount_vnd = 261.500 VND` vượt qua Q04 (đúng kiểu số nguyên không âm, trạng thái hợp lệ) nhưng bị Q01 bắt vì lệch với `261.000 VND` tại `data/integration/payments_ledger.csv` (dòng 291). Validity (Q04) chỉ kiểm tra kiểu dữ liệu và miền giá trị nội tại của từng bản ghi nên không phát hiện được con số đúng định dạng nhưng sai sự thật nghiệp vụ hay thiếu giao dịch thanh toán. Trong hệ thống thực tế, accuracy cần đối chứng với nguồn sự thật độc lập (system of record) như sổ cái thanh toán, sao kê cổng thanh toán/ngân hàng hoặc sổ kế toán theo khóa `(order_id, source_seq)` và mốc cutoff.

## R3 · Hợp đồng và RACI

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

Theo `results/ci/results.xml` và `results/ci/summary.json`, `minor_rename` bị chặn với `BREAKING_REQUIRES_MAJOR` (đổi tên tạo 2 thay đổi breaking `REMOVE status` + `ADD order_status` nhưng chỉ tăng minor `1.4.0 → 1.5.0`), `major_unapproved` bị chặn với `MISSING_CONSUMER_APPROVAL` (thiếu phê duyệt khớp version và SHA-256 của candidate), còn `major_approved` đạt `MIGRATION_VERIFIED` nhờ đủ phê duyệt từ base, khớp migration và qua fixture `orders_v2.jsonl`. Khi đổi `status` sang `order_status`, cần nâng lên phiên bản major `2.0.0`, giữ song song hai cột tối thiểu 30 ngày (expand–contract) để consumer chuyển đổi an toàn, và lấy đủ phê duyệt từ 3 consumer bắt buộc (`revenue_dashboard`, `cancel_training_set`, `orders_agent`). Một dòng RACI đầy đủ từ `contracts/ownership.yaml`: **R** = `orders_steward`, `platform_custodian`; **A** = `orders_owner` (duy nhất 1 A); **C** = `privacy_officer`, `revenue_dashboard`, `cancel_training_set`, `orders_agent`; **I** = không khai báo tường minh trong tệp ownership (có thể thông báo tới các nhóm vận hành/đọc báo cáo khi phát hành).

## R4 · Lineage và độ phủ

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Trong `results/lineage/deck/events.jsonl`, job `normalize_orders` chạy với `runId` thật là `7924f02e-8cad-5692-bb04-7b3993fccb16` (input `bronze.order_events` gắn version `delta:14`), tạo chuỗi đường đi cấp cột trong `results/lineage/deck/impact.json`: `source.orders/status → bronze.order_events/after.status → silver.orders/status → serving.orders_agent/order_status`. Với độ phủ `2/3` (`results/lineage/deck/impact.json`), hệ thống chỉ kết luận được `CONFIRMED_IMPACT` từ `bronze.order_events/after.status` tới view, còn từ nguồn `source.orders/status` chỉ có thể kết luận `POSSIBLE_IMPACT` vì cạnh đầu chưa có bằng chứng runtime. Để nâng lên xác nhận chắc chắn, cần bổ sung cặp sự kiện `START` và `COMPLETE` của job `ingest_orders` có facet `columnLineage` nối `source.orders/status → bronze.order_events/after.status`, khi đó `results/lineage/full/impact.json` đạt độ phủ `3/3` và chuyển kết luận sang `CONFIRMED_IMPACT`.

## R5 · Quyền đọc và lưu giữ

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

Theo `results/audit.jsonl` và `results/access.json`, `req-01` (`agent_north`, vùng `NORTH`) được `ALLOW / ALLOW_REGION` với `row_count = 1` và `sql_calls = 1` (trả đơn `O-1042`, `masked_email = n***@orders.invalid`, `delivery_note` đã che `[PHONE]`), còn `req-03` (`agent_north` yêu cầu `SOUTH`) bị `DENY / REGION_DENIED` với `row_count = 0` và `sql_calls = 0`. Trên tập kiểm công khai (`results/pii.json`), detector đạt `precision = 1.0`, `recall = 1.0` (`tp = 78`, `fp = 0`, `fn = 0`, `errors = []`) nên không ghi nhận ca báo nhầm hay bỏ sót; khi detector bỏ sót dữ liệu ngoài mẫu (như họ tên hoặc định dạng mới), nhãn `restricted`/`internal` trong `contracts/customers.odcs.yaml` kết hợp với projection cố định của view vẫn ngăn cột nhạy cảm bị truy xuất. Theo `docs/LEGAL_NOTES.md`, các trường cần bảo vệ gồm `full_name`, `email`, `phone`, `national_id`, khóa liên kết `customer_id` và PII trong `delivery_note` theo Luật 91/2025/QH15 (Điều 2 khoản 1, 11; Điều 3 khoản 2–4; Điều 14 khoản 1, 3) và Nghị định 356/2025/NĐ-CP (Điều 3 khoản 1, 7, 11; Điều 9 khoản 2 điểm b–c). View `serving.orders_agent` đáp ứng nguyên tắc giảm thiểu dữ liệu (loại bỏ cột `restricted`/`internal`, lọc vùng theo principal tin cậy, che email và ẩn span trong ghi chú), nhưng email đã che và `order_id` vẫn có thể liên kết lại nên chưa phải khử nhận dạng tuyệt đối (Điều 2 khoản 11); đề xuất lưu `quarantine` tối đa **30 ngày** để đối soát và phát lại, xóa sớm hơn ngay khi hoàn thành mục đích (Luật 91 Điều 3 khoản 4, Điều 14; Nghị định 356 Điều 9 khoản 2 điểm c).
