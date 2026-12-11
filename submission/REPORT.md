# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: _(điền)_ · MSSV: _(điền)_ · Máy đo (CPU, số lõi, OS, Python): _(điền)_

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** Mình đo độ trễ bằng p95 TTFT của các request thành công. TTFT cho biết người dùng đợi bao lâu từ lúc gửi yêu cầu đến khi thấy token đầu tiên. TPOT đo thời gian trung bình để sinh mỗi token tiếp theo. Một câu trả lời có thể bắt đầu nhanh rồi hiện từng chữ chậm, nên mình theo dõi hai chỉ số riêng. Để đo availability, mình lấy số request trả HTTP 200 chia cho tổng số request. Lab đặt mục tiêu p95 TTFT tối đa 800 ms và availability ít nhất 99% trong 30 ngày. Ở lần chạy baseline, 137/137 request thành công (`results/baseline.json`).

**A2.** Từ `results/baseline.requests.jsonl`, mình lấy 137 giá trị `ttft_ms` của các request trả HTTP 200 rồi xếp từ thấp đến cao. Lab lấy phần tử ở chỉ số `int(0.95 * 137) = 130`. Vì danh sách đếm từ 0, đó là phần tử thứ 131. Kết quả là **268 ms**, khớp với p95 trong `results/baseline.json`.

**A3.** Với SLO 99%, tối đa 1% số request có thể thất bại. Quy ra thời gian, 1% của 43.200 phút trong 30 ngày là **432 phút** (7 giờ 12 phút). Nếu tải đều ở mức 300 request/phút, trong 30 ngày có 12.960.000 request. Ngân sách lỗi khi đó là **129.600 request**.

## Phần B: Resilience dưới chaos

**B1.** Mỗi ô ghi tỷ lệ thành công, p95 TTFT tính bằng ms và số lần gọi provider trên mỗi request. Ô có dấu `—` ở cột p95 là lượt đo không có request thành công.

| Thay đổi | errors: success / p95 / amp | outage: success / p95 / amp | ratelimit: success / p95 / amp |
|---|---|---|---|
| Starter (`results/before/chaos.json`) | 76,81% / 155,2 / 1,000× | 0,00% / — / 1,000× | 85,19% / 267,8 / 1,000× |
| Chọn mã lỗi để retry (`results/cp2/01-retryable.json`) | 76,81% / 155,5 / 1,000× | 0,00% / — / 1,000× | 85,19% / 281,5 / 1,000× |
| Thêm backoff và jitter (`results/cp2/02-backoff.json`) | 76,81% / 157,5 / 1,000× | 0,00% / — / 1,000× | 85,19% / 275,1 / 1,000× |
| Thêm circuit breaker (`results/cp2/03-breaker.json`) | 76,81% / 159,0 / 1,000× | 0,00% / — / 0,130× | 85,19% / 269,4 / 1,000× |
| Tăng lên hai lượt mỗi model (`results/cp2/04-attempts.json`) | 94,20% / 201,8 / 1,232× | 0,00% / — / 0,203× | 85,19% / 274,9 / 1,000× |
| Bật fallback (`results/chaos.json`) | 100,00% / 176,9 / 1,290× | 100,00% / 105,5 / 1,203× | 85,19% / 225,5 / 1,074× |

Hai bước đầu chuẩn bị điều kiện retry và cách chờ. Retry bắt đầu chạy khi tăng số lượt mỗi model lên hai. Trong `outage`, circuit breaker giảm số lần gọi provider từ 69 xuống 9. Bật fallback sau đó giúp cả 69 request có câu trả lời.

**B2.** Mình retry HTTP 500, 502, 503 và 504 vì các lỗi này có thể hết ở lần gọi sau. Mỗi model được gọi tối đa hai lần, gồm lượt đầu và một lượt retry. Lượt retry chờ ngẫu nhiên từ 0 đến 50 ms để các request lỗi cùng lúc khỏi dồn vào provider cùng một nhịp. Với 400 cần sửa nội dung request, còn 401 cần kiểm tra lại thông tin xác thực. Gửi lại y nguyên chỉ làm tăng tải. Với 429, mình ưu tiên giới hạn TTFT như ở B3.

Circuit breaker theo dõi từng model. Sau 5 lần gọi lỗi liên tiếp, breaker mở trong 2 giây rồi cho một request vào thăm dò. Nếu model chính chưa phục hồi, gateway có thể dùng `fallback-small` để vẫn trả lời được.

**B3.** Khi thử retry 429 theo `retry-after`, phải đợi ít nhất 1 giây mới gọi lại. Tỷ lệ thành công tăng từ **85,19% lên 90,12%**, nhưng p95 TTFT tăng từ **225,5 ms lên 1.152,2 ms**, vượt mốc 800 ms. Tỷ lệ request vừa thành công vừa có TTFT trong ngưỡng giảm từ **85,19% xuống 82,72%**. Số lần gọi provider trên mỗi request cũng tăng từ **1,074 lên 1,321** (`results/chaos.json` và `results/cp2/05-retry-429.json`).

Mình chọn bỏ lượt retry cùng model khi gặp 429. Kết quả là ít request thành công hơn, nhưng có nhiều request thành công trong ngưỡng 800 ms hơn. Gateway vẫn có thể thử fallback, song hai model dùng chung hạn mức token theo API key.

## Phần C: Công bằng giữa tenant và load shedding

**C1.** `main-large` có 6 slot. Một request sinh 32 token giữ slot khoảng 0,37 giây, gồm khoảng 120 ms đến token đầu tiên và 31 × 8 ms cho phần còn lại. Công suất ước tính là 6 / 0,37, khoảng 16 request/giây. Chia cho ba tenant thì mỗi tenant có khoảng 5,4 request/giây, nên mình đặt mức nạp là 5,5. Bucket đầy chứa 8 token, đủ để nhận một đợt 8 request đến cùng lúc. Một bucket cạn mất gần 1,5 giây để đầy lại nếu không có request mới. Mỗi request dùng một token. Khi hết token, gateway trả 429.

**C2.** Mình đặt ngưỡng 12 request đang xử lý, tương đương 6 request giữ slot và khoảng một lượt nữa đang chờ khi model chính bận. Khi chạm ngưỡng, gateway trả 503 ngay để request mới khỏi làm hàng đợi dài thêm. Bảng ghi số request thành công và có TTFT không quá 800 ms, kèm p95 TTFT của các request thành công. Số đo lấy từ `results/before/fairness.json` và `results/fairness.json`.

| Tenant | Trong ngưỡng trước → sau | p95 TTFT trước → sau |
|---|---:|---:|
| `shop` | 4/36 (11,11%) → 36/36 (100%) | 12.612,2 ms → 398,8 ms |
| `noisy` | 17/305 (5,57%) → 61/305 (20%) | 13.148,4 ms → 371,2 ms |

Sau khi bật giới hạn, `noisy` nhận 243 phản hồi 429 do hết token và một phản hồi 503 do chạm ngưỡng tải. Nhờ hàng đợi ngắn hơn, chính `noisy` cũng có thêm request hoàn thành trong ngưỡng.

**C3.** Nếu ba replica giữ bucket riêng trong bộ nhớ, một tenant đi qua cả ba có thể dùng tới 16,5 request/giây và gửi dồn 24 request. Khi triển khai thật, các replica có thể dùng chung bucket theo tenant trong Redis. Lua thực hiện nạp, kiểm tra và trừ token trong cùng một thao tác nguyên tử, nên hai replica không thể tiêu cùng một phần hạn mức. Hạn mức nên tính theo token đầu vào và đầu ra vì request dài tốn tài nguyên hơn. Gateway có thể tính token đầu vào, tạm giữ phần dành cho đầu ra rồi điều chỉnh theo số token thực tế sau khi stream kết thúc.

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered: _(điền)_

**D2.** Kiểm Little's law: _(điền)_

**D3.** Số replica cho 60 req/s và giả định: _(điền)_

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule: _(điền)_

**E2.** Runbook cảnh báo page nhanh: _(điền)_

**E3.** Postmortem sự cố `fast_burn` (≤ 1 trang): _(điền)_

## Ghi chú dùng AI

Ở CP2, mình dùng Codex để chỉnh policy, chạy các lượt đo và dùng `viet-humanize` để sửa câu chữ trong mục B. Số liệu trong bảng được đối chiếu với từng tệp JSON do lab sinh. Các mốc đóng, mở và thăm dò của circuit breaker được kiểm tra bằng đồng hồ mô phỏng.

Ở CP3, mình dùng Codex để chỉnh policy và đo fairness trước/sau, rồi dùng `viet-humanize` để biên tập mục C. Số trong bảng được đối chiếu với kết quả fairness và log request. Token bucket được kiểm tra khi nhiều request đến cùng lúc và khi token được nạp lại.
