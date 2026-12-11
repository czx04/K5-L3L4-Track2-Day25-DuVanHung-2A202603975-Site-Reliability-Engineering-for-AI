# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: Dư Văn Hùng · MSSV: 2A202603975 · Máy đo: Apple M1, 8 lõi, macOS 26.3, Python 3.12.6

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** Mình đo độ trễ bằng p95 TTFT của các request thành công. TTFT cho biết người dùng đợi bao lâu từ lúc gửi yêu cầu đến khi thấy token đầu tiên. TPOT đo thời gian trung bình để sinh mỗi token tiếp theo. Một câu trả lời có thể bắt đầu nhanh rồi hiện từng chữ chậm, nên mình theo dõi hai chỉ số riêng. Để đo availability, mình lấy số request trả HTTP 200 chia cho tổng số request. Lab đặt mục tiêu p95 TTFT tối đa 800 ms và availability ít nhất 99% trong 30 ngày. Ở lần chạy baseline ban đầu, 137/137 request thành công (`results/before/baseline.json`).

**A2.** Từ log baseline ban đầu, mình lấy 137 giá trị `ttft_ms` của các request trả HTTP 200 rồi xếp từ thấp đến cao. Lab lấy phần tử ở chỉ số `int(0.95 * 137) = 130`. Vì danh sách đếm từ 0, đó là phần tử thứ 131. Kết quả là **268 ms**, khớp với p95 trong tệp tổng hợp (`results/before/baseline.requests.jsonl`).

Ở baseline chạy lại với policy cuối, p95 TTFT là 158,9 ms và chỉ 107/137 request thành công (78,10%). Có 30 request nhận 429 vì hết token trong bucket của tenant, nên lượt này trượt mục tiêu availability (`results/baseline.json`).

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
| Bật fallback (`results/cp2/after.json`) | 100,00% / 176,9 / 1,290× | 100,00% / 105,5 / 1,203× | 85,19% / 225,5 / 1,074× |

Hai bước đầu chuẩn bị điều kiện retry và cách chờ. Retry bắt đầu chạy khi tăng số lượt mỗi model lên hai. Trong `outage`, circuit breaker giảm số lần gọi provider từ 69 xuống 9. Bật fallback sau đó giúp cả 69 request có câu trả lời.

**B2.** Mình retry HTTP 500, 502, 503 và 504 vì các lỗi này có thể hết ở lần gọi sau. Mỗi model được gọi tối đa hai lần, gồm lượt đầu và một lượt retry. Lượt retry chờ ngẫu nhiên từ 0 đến 50 ms để các request lỗi cùng lúc khỏi dồn vào provider cùng một nhịp. Với 400 cần sửa nội dung request, còn 401 cần kiểm tra lại thông tin xác thực. Gửi lại y nguyên chỉ làm tăng tải. Với 429, mình ưu tiên giới hạn TTFT như ở B3.

Circuit breaker theo dõi từng model. Sau 5 lần gọi lỗi liên tiếp, breaker mở trong 2 giây rồi cho một request vào thăm dò. Nếu model chính chưa phục hồi, gateway có thể dùng `fallback-small` để vẫn trả lời được.

**B3.** Khi thử retry 429 theo `retry-after`, phải đợi ít nhất 1 giây mới gọi lại. Tỷ lệ thành công tăng từ **85,19% lên 90,12%**, nhưng p95 TTFT tăng từ **225,5 ms lên 1.152,2 ms**, vượt mốc 800 ms. Tỷ lệ request vừa thành công vừa có TTFT trong ngưỡng giảm từ **85,19% xuống 82,72%**. Số lần gọi provider trên mỗi request cũng tăng từ **1,074 lên 1,321** (`results/cp2/after.json` và `results/cp2/05-retry-429.json`).

Mình chọn bỏ lượt retry cùng model khi gặp 429. Kết quả là ít request thành công hơn, nhưng có nhiều request thành công trong ngưỡng 800 ms hơn. Gateway vẫn có thể thử fallback, song hai model dùng chung hạn mức token theo API key.

Khi chạy lại với policy cuối, `errors` đạt 98,55% thành công với 1,319 lần gọi provider mỗi request. `outage` đạt 100% với 1,203 lần gọi mỗi request (`results/chaos.json`).

## Phần C: Công bằng giữa tenant và load shedding

**C1.** `main-large` có 6 slot. Một request sinh 32 token giữ slot khoảng 0,37 giây, gồm khoảng 120 ms đến token đầu tiên và 31 × 8 ms cho phần còn lại. Công suất ước tính khoảng 16 request/giây. Chia đều cho ba tenant thì được khoảng 5,4 request/giây mỗi tenant. Mình tăng mức nạp từ 5,5 lên 7 ở lượt kiểm tra cuối để tenant có thể dùng thêm công suất khi tải từ các tenant khác thấp. Ngưỡng tải chung vẫn kiểm soát hàng đợi khi nhiều tenant gửi dồn. Bucket đầy chứa 8 token và mỗi request dùng một token. Khi hết token, gateway trả 429.

**C2.** Mình đặt ngưỡng 12 request đang xử lý, tương đương 6 request giữ slot và khoảng một lượt nữa đang chờ khi model chính bận. Khi chạm ngưỡng, gateway trả 503 ngay để request mới khỏi làm hàng đợi dài thêm. Bảng ghi số request thành công và có TTFT không quá 800 ms, kèm p95 TTFT của các request thành công. Số đo lấy từ `results/before/fairness.json` và `results/fairness.json`.

| Tenant | Trong ngưỡng trước → sau | p95 TTFT trước → sau |
|---|---:|---:|
| `shop` | 4/36 (11,11%) → 36/36 (100%) | 12.612,2 ms → 362,8 ms |
| `noisy` | 17/305 (5,57%) → 75/305 (24,59%) | 13.148,4 ms → 395,8 ms |

Sau khi bật giới hạn, `noisy` nhận 228 phản hồi 429 do hết token và 2 phản hồi 503 do chạm ngưỡng tải. Nhờ hàng đợi ngắn hơn, chính `noisy` cũng có thêm request hoàn thành trong ngưỡng.

**C3.** Nếu ba replica giữ bucket riêng trong bộ nhớ, một tenant đi qua cả ba có thể dùng tới 21 request/giây và gửi dồn 24 request. Khi triển khai thật, các replica có thể dùng chung bucket theo tenant trong Redis. Lua thực hiện nạp, kiểm tra và trừ token trong cùng một thao tác nguyên tử, nên hai replica không thể tiêu cùng một phần hạn mức. Hạn mức nên tính theo token đầu vào và đầu ra vì request dài tốn tài nguyên hơn. Gateway có thể tính token đầu vào, tạm giữ phần dành cho đầu ra rồi điều chỉnh theo số token thực tế sau khi stream kết thúc.

## Phần D: Capacity, đầu gối, Little's law

**D1.** Lab đánh dấu đầu gối ở bậc đầu tiên có dưới 99% request vừa thành công vừa nhận token đầu trong 800 ms. Bản gốc chạm mốc này ở **16 req/s**, khi p95 TTFT đã lên 1.412,1 ms. Với policy cuối, mốc này là **12 req/s** vì 2 trong 71 request thất bại, dù p95 TTFT vẫn là 485,0 ms.

| Tải đặt (req/s) | Goodput bản gốc (req/s) | Goodput policy hiện tại (req/s) |
|---:|---:|---:|
| 4 | 3,50 | 3,50 |
| 8 | 6,33 | 6,33 |
| 12 | 11,83 | 11,50 |
| 16 | 6,67 | 15,00 |
| 20 | 4,00 | 15,17 |
| 24 | 4,17 | 15,00 |
| 28 | 3,17 | 15,50 |

Ở bậc 28 req/s, p95 TTFT giảm từ 6.230,6 ms xuống 547,2 ms. Goodput ở bậc này bằng **100% goodput đỉnh** trong lượt đo policy cuối, vượt mốc 80% của CP4. Lúc quá tải, 52,54% request vẫn thành công trong ngưỡng. Số đo trước và sau lấy từ `results/before/ramp.csv` và `results/ramp.csv`.

**D2.** Dùng Little’s law `L = λW` cho các request đang giữ slot. Với 6 slot và thời gian giữ slot danh nghĩa khoảng 0,368 giây (120 ms đến token đầu tiên, rồi 31 × 8 ms), thông lượng lý thuyết khoảng 16,3 req/s. Ở tải nhẹ, 137 request trong log baseline ban đầu có `total_ms` trung bình 448,5 ms. Lấy thời gian đó làm xấp xỉ cho `W` thì được 6 / 0,4485 ≈ 13,4 req/s. Số đo này tính cả thời gian đi qua gateway và có thể lẫn thời gian chờ (`results/before/baseline.requests.jsonl`).

Goodput cao nhất của policy cuối là 15,50 req/s, nằm giữa hai ước tính. Lab đếm request tốt của cả bậc, kể cả request hoàn thành sau khi ngừng gửi tải, rồi chia cho 6 giây phát tải. Con số đó có thể cao hơn thông lượng duy trì lâu dài.

**D3.** Bậc 8 req/s là bậc cao nhất còn đạt ngưỡng 99% trong lượt ramp cuối. Chia 60 cho tải danh nghĩa 8 thì cần ít nhất 8 cặp gateway và provider. Nếu tính thận trọng theo goodput 6,33 req/s đo ở bậc đó, 60 / 6,33 ≈ 9,48, tức **10 gateway và 10 provider** khi ghép theo cặp. Ước tính này giả định tải chia đều và workload giống lượt đo. Ramp chỉ chạy 6 giây mỗi bậc nên cần đo lâu hơn để xác nhận SLO.

## Phần E: Cảnh báo, runbook, postmortem

**E1.** SLO 99% cho phép lỗi trên 1% tổng request. Burn rate là tỷ lệ lỗi quan sát được chia cho 1%. Mỗi rule chỉ kích hoạt khi burn rate vượt ngưỡng ở cả hai cửa sổ. Nếu lưu lượng đều, phần ngân sách tiêu ở ngưỡng trong cửa sổ dài được tính bằng burn rate × số phút của cửa sổ / 43.200.

| Rule | Cửa sổ dài / ngắn | Ngưỡng | Ngân sách tiêu ở ngưỡng |
|---|---:|---:|---:|
| `page-fast` | 1 giờ / 5 phút | 14,4× | 2% |
| `page-slow` | 6 giờ / 30 phút | 6× | 5% |
| `ticket-chronic` | 3 ngày / 6 giờ | 1× | 10% |

Replay có tải ngày và đêm, nên ngân sách thực tế phụ thuộc số request trong từng cửa sổ. `fast_burn` được page sau 34 phút, `slow_burn` sau 273 phút, còn `chronic` có ticket sau 2.200 phút. `blip` không gọi người trực và không có page nhiễu (`results/alerts.json`).

**E2.** Runbook cho `page-fast`.

1. Xác nhận cảnh báo rồi xem burn rate 5 phút và 1 giờ, lượng request, tỷ lệ lỗi, p95 TTFT và goodput. Tách chỉ số theo tenant và model để biết lỗi tập trung ở đâu.
2. Trong log, xem `status`, `reason`, `model` và `fallback` để phân biệt lỗi provider, 429 do giới hạn và 503 do từ chối sớm. Xem thêm `attempts`, `ttft_ms` và `correlation_id` để phát hiện retry làm tăng tải và lần theo request bị chậm.
3. Nếu lỗi tập trung ở model chính, kiểm tra breaker và sức tải của fallback trước khi chuyển thêm lưu lượng. Nếu hàng đợi phình do một tenant, siết giới hạn của tenant đó trước. Sau mỗi thay đổi, xem lại goodput và tỷ lệ lỗi của các tenant còn lại.
4. Báo đội phụ trách provider nếu model chính tiếp tục lỗi và burn 5 phút chưa giảm sau 10 phút giảm tải, hoặc báo ngay nếu fallback cũng lỗi. Đóng sự cố khi cả hai cửa sổ xuống dưới ngưỡng page và tỷ lệ lỗi cùng p95 TTFT ổn định trong ngưỡng SLO ít nhất 15 phút.

**E3.** Postmortem mô phỏng của `fast_burn`.

- **Tác động.** Kịch bản đặt tỷ lệ lỗi ở 25% trong 60 phút. Theo replay, sự cố tiêu **4,66% ngân sách lỗi 30 ngày** sau khi trừ mức lỗi nền.
- **Diễn biến.** Tỷ lệ lỗi tăng ở phút 7.800. `page-fast` báo ở phút 7.834, sau 34 phút. Kịch bản đưa tỷ lệ lỗi về nền từ phút 7.860. Replay không ghi nhận thao tác khôi phục của người trực.
- **Giả thuyết nguyên nhân.** Model chính có thể đã quá tải. Replay chỉ tạo chuỗi tỷ lệ lỗi nên chưa đủ dữ liệu để xác định lỗi đến từ provider, hàng đợi hay gateway. Khi gặp sự cố thật, cần đối chiếu tỷ lệ 503 theo model, mức dùng slot và số lượt gọi trên mỗi request.
- **Điều làm tốt và điều cần sửa.** Cặp cửa sổ phát hiện sự cố kéo dài mà không page vì spike ngắn. Độ trễ 34 phút vẫn đáng lưu ý với mức lỗi 25%. Cần tín hiệu chẩn đoán sẵn để người trực xác định nguyên nhân ngay khi nhận page.
- **Việc tiếp theo.** Đội SRE bổ sung biểu đồ lỗi và số lượt gọi theo model trước buổi diễn tập kế tiếp. Đội gateway chạy lại kịch bản quá tải với breaker và fallback, rồi ghi goodput của từng tenant để kiểm tra mức giảm tác động.

## Ghi chú dùng AI

Ở CP2, mình dùng Codex để chỉnh policy, chạy các lượt đo. Số liệu trong bảng được đối chiếu với từng tệp JSON do lab sinh. Các mốc đóng, mở và thăm dò của circuit breaker được kiểm tra bằng đồng hồ mô phỏng.

Ở CP3, mình dùng Codex để chỉnh policy và đo fairness trước/sau. Số trong bảng được đối chiếu với kết quả fairness và log request. Token bucket được kiểm tra khi nhiều request đến cùng lúc và khi token được nạp lại.

Ở CP4, mình dùng Codex để chạy ramp và tính lại các số trong mục D. Bảng được đối chiếu với CSV và thời gian phục vụ được tính từ log baseline.

Ở CP5, mình dùng Codex để cấu hình và chạy replay. Thời điểm cảnh báo và phần ngân sách đã tiêu được đối chiếu với kết quả replay.
