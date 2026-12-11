# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: _(điền)_ · MSSV: _(điền)_ · Máy đo (CPU, số lõi, OS, Python): _(điền)_

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** Mình đo độ trễ bằng p95 TTFT của các request thành công. TTFT cho biết người dùng đợi bao lâu từ lúc gửi yêu cầu đến khi thấy token đầu tiên. TPOT đo thời gian trung bình để sinh mỗi token tiếp theo. Một câu trả lời có thể bắt đầu nhanh rồi hiện từng chữ chậm, nên mình theo dõi hai chỉ số riêng. Để đo availability, mình lấy số request trả HTTP 200 chia cho tổng số request. Lab đặt mục tiêu p95 TTFT tối đa 800 ms và availability ít nhất 99% trong 30 ngày. Ở lần chạy baseline, 137/137 request thành công (`results/baseline.json`).

**A2.** Từ `results/baseline.requests.jsonl`, mình lấy 137 giá trị `ttft_ms` của các request trả HTTP 200 rồi xếp từ thấp đến cao. Lab lấy phần tử ở chỉ số `int(0.95 * 137) = 130`. Vì danh sách đếm từ 0, đó là phần tử thứ 131. Kết quả là **268 ms**, khớp với p95 trong `results/baseline.json`.

**A3.** Với SLO 99%, tối đa 1% số request có thể thất bại. Quy ra thời gian, 1% của 43.200 phút trong 30 ngày là **432 phút** (7 giờ 12 phút). Nếu tải đều ở mức 300 request/phút, trong 30 ngày có 12.960.000 request. Ngân sách lỗi khi đó là **129.600 request**.

## Phần B: Resilience dưới chaos

**B1.** Bảng trước/sau theo từng hook:

| Thay đổi | errors: success / p95 / amp | outage: success / p95 / amp | ratelimit: success / p95 / amp |
|---|---|---|---|
| starter (`results/before/chaos.json`) | _(điền)_ | _(điền)_ | _(điền)_ |
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

**B2.** Status được retry và lý do: _(điền)_

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`: _(điền)_

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`: _(điền)_

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau: _(điền)_

**C3.** Token bucket khi có nhiều replica và bản production: _(điền)_

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered: _(điền)_

**D2.** Kiểm Little's law: _(điền)_

**D3.** Số replica cho 60 req/s và giả định: _(điền)_

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule: _(điền)_

**E2.** Runbook cảnh báo page nhanh: _(điền)_

**E3.** Postmortem sự cố `fast_burn` (≤ 1 trang): _(điền)_

## Ghi chú dùng AI

_(điền)_
