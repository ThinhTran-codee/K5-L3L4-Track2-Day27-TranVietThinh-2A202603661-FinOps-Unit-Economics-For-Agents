# Bài làm Ngày 27 · FinOps

Họ tên:Trần Việt Thịnh  
Mã sinh viên:2A202603661

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. **So sánh B (Haiku) vs A (Sonnet):**
   - **Per call:** B (`$0.0005/call`) rẻ hơn A (`$0.0100/call`) **20 lần**.
   - **Per resolved ticket:** B (`$0.6486/resolved ticket`, từ `$45.40 / 70`) đắt hơn A (`$0.1652/resolved ticket`, từ `$15.20 / 92`) khoảng **3.93 lần**.
   - **Term chiếm phần lớn cost của B:** `human_escalation_cost_usd` = `30 × $1.50 = $45.00` trên tổng `$45.40`, chiếm **99.12%** tổng chi phí của B (chi phí model + tool chỉ là `$0.40`, tức 0.88%).
2. **Giá trị escalation cost hòa vốn giữa A và B:**
   - Gọi chi phí escalation là $H$:
     - $\text{Cost/resolved}_A = \frac{3.20 + 8H}{92}$
     - $\text{Cost/resolved}_B = \frac{0.40 + 30H}{70}$
   - Cho hai vế bằng nhau: $70(3.20 + 8H) = 92(0.40 + 30H) \Rightarrow 187.2 = 2200H \Rightarrow H \approx \$0.0851\text{/ticket}$ (khoảng **8.5 cent/ticket**). Chỉ khi chi phí escalate sang người thấp hơn mức này thì cấu hình Haiku mới rẻ hơn Sonnet tính trên mỗi ticket giải quyết được.
3. **Vì sao đo theo "requests served" hay "per token" có thể đánh lừa đội vận hành:**
   - Chỉ đo chi phí đầu vào kỹ thuật mà bỏ qua **kết quả kinh doanh (resolution rate)** và số vòng lặp/retry của agent.
   - Ẩn đi **chi phí thất bại (failure cost)** và chi phí ngoại biên (tool calls, human escalation) — những khoản thường lớn hơn chi phí token gấp nhiều lần.
   - Tối ưu cục bộ theo `$/token` hoặc `$/request` (chọn model rẻ hơn) có thể làm giảm tỷ lệ giải quyết, đẩy mạnh escalation và khiến tổng chi phí thực tế (`$/resolved ticket`) tăng vọt.

## Bài 2 · Visibility & attribution

1. **Trả lời CFO và tác động của `(untagged)`:**
   - Theo report showback môi trường `prod` (tổng `$0.3237`), tenant tốn nhất là **`acme`** (`$0.1320`, chiếm **40.8%**), tiếp theo là **`lawfirm`** (`$0.1160`, chiếm **35.8%**) và **`startup_x`** (`$0.0487`, chiếm **15.1%**).
   - Tuy nhiên, nhóm **`(untagged)`** theo tenant chiếm **`$0.0270` (8.3%)** — lớn hơn khoảng cách giữa `acme` và `lawfirm` (`$0.1320 - $0.1160 = $0.0160`). Nếu khoản `(untagged)` này thực chất thuộc về `lawfirm`, thì `lawfirm` (`$0.1430`) mới là tenant tốn nhất chứ không phải `acme`. Ngoài ra, tỉ lệ spend prod thiếu tag bắt buộc (`user_id` hoặc `feature`) là **5.8%** (`$0.01875`), làm giảm độ chính xác khi bóc tách theo feature.
2. **Luật ở gateway để đưa `untagged_share` về 0 mà không chặn nhầm request hợp lệ:**
   - **Tự động điền tag (auto-enrichment) tại gateway:** trích xuất `user_id` và `tenant` từ JWT / API key đã xác thực, gắn `env` từ cấu hình môi trường của chính gateway, và ánh xạ `feature` mặc định từ endpoint/service identity khi client chưa gửi.
   - **Triển khai theo 2 pha:** bật chế độ *audit/warning* trước (log cảnh báo + báo về chủ sở hữu API key, enforce cứng ở `dev`/`staging` trước), sau khi tỷ lệ thiếu tag về 0% mới bật *hard reject* (`HTTP 400`) cho request thiếu `user_id`, `feature`, `model` ở `prod`.
3. **Chọn showback hay chargeback và rủi ro:**
   - Bắt đầu bằng **showback**, vì dữ liệu hiện vẫn còn **8.3% `(untagged)` theo tenant** và **5.8% thiếu tag bắt buộc**; chargeback ngay khi dữ liệu chưa sạch sẽ gây tranh chấp hóa đơn và mất niềm tin. Showback giúp xác minh độ chính xác của tagging và giúp các tenant chủ động tối ưu trước.
   - **Rủi ro của showback:** do chưa trừ trực tiếp vào ngân sách/hóa đơn, các team hoặc tenant có thể **thiếu động lực tài chính** để tối ưu (xem báo cáo nhưng không hành động), dẫn tới chi phí vẫn tăng cho đến khi áp hạn mức ngân sách hoặc chuyển sang chargeback.

## Bài 3 · Routing & cascade theo Pareto

1. **Ngưỡng được chọn với gate 90% (`human_cost_usd=0.0`):**
   - Ngưỡng tối ưu là **`0.6`** (escalate **17.4%**, resolution **90.5%**, cost **`$0.00199/resolved`**).
   - So với baseline gọi thẳng Sonnet (`$0.00819/resolved`, resolution 98.3%), ngưỡng `0.6` tiết kiệm **75.6%** cost per resolved ticket.
2. **Khi chạy lại với `human_cost_usd=1.5`:**
   - Ngưỡng tối ưu nhảy từ `0.6` lên **`1.0`** (escalate 100%, resolution 98.3%, `$0.03454/resolved`), trong khi `th=0.6` tăng vọt lên `$0.15945/resolved`. Thậm chí baseline gọi thẳng Sonnet (`$0.03413/resolved`) còn rẻ hơn mọi ngưỡng cascade.
   - **Lý do:** mỗi ticket thất bại tốn `$1.50` — đắt gấp ~180 lần một lần gọi Sonnet (`~$0.008`). Do đó chỉ cần giảm nhẹ resolution rate (từ 98.3% xuống 90.5%) sẽ phát sinh chi phí human escalation khổng lồ, xóa sạch mọi khoản tiết kiệm từ Haiku.
3. **Ở ngưỡng nào cascade đắt hơn gọi thẳng Sonnet?**
   - Ở ngưỡng **`1.0`** (`$0.00860/resolved` so với `$0.00819/resolved` của Sonnet-only, đắt hơn ~5%).
   - **Giải thích:** mỗi ticket escalate phải trả **cả hai lần call** (`Haiku + Sonnet`). Khi ngưỡng đẩy tỷ lệ escalate lên 100%, mọi ticket đều chạy Haiku rồi vẫn phải gọi Sonnet, nên tổng chi phí bằng chi phí Sonnet cộng thêm toàn bộ chi phí Haiku bị lãng phí (`+$0.00041/resolved`).
4. **Cần kiểm thêm gì trước khi đưa ngưỡng vào production?**
   - **Calibration của confidence trên dữ liệu thật:** kiểm tra xem điểm confidence của model nhỏ có tương quan chặt với độ chính xác thực tế trên golden eval set production hay bị overconfident.
   - **Độ trễ (p95 latency / TTFT):** ticket bị escalate phải chờ tuần tự 2 lần gọi model (Haiku → Sonnet), cần chắc chắn không vi phạm SLO độ trễ.
   - **Chi phí escalation & phân loại rủi ro:** đo đúng `human_cost_usd` thực tế, tránh dùng cascade cho các luồng rủi ro cao, và rollout qua **shadow mode / canary / A/B test** kèm giám sát drift của tỷ lệ escalate theo thời gian.

## Bài 4 · Prompt caching

1. **Hit rate hòa vốn với TTL 5 phút và TTL 1 giờ (Sonnet 5.5):**
   - **TTL 5 phút** (`write_mult = 1.25`, `read_mult = 0.05`): hòa vốn ở **20.8%** (`0.25 / 1.20`).
   - **TTL 1 giờ** (`write_mult = 2.0`, `read_mult = 0.05`): hòa vốn ở **51.3%** (`1.0 / 1.95`).
   - **Khi nào nên trả thêm cho TTL 1 giờ:** khi traffic thưa (khoảng cách giữa các request dùng chung prefix thường dài hơn 5 phút nhưng nhỏ hơn 1 giờ, ví dụ agent nội bộ ít user, session multi-turn kéo dài 15–45 phút) khiến TTL 5 phút bị hết hạn liên tục và làm hit rate tụt sâu, trong khi TTL 1 giờ kéo hit rate lên đủ cao để bù đắp phần write premium 2×.
2. **Vì sao layout "order ID lên đầu" làm hit rate gần như về 0 mà vẫn phải trả write premium?**
   - Prefix cache khớp **chính xác từ token đầu tiên** (`shared_prefix_tokens` dừng ngay ở segment khác đầu tiên). Khi đặt `order_id` lên đầu, hai đơn hàng khác nhau có `shared_prefix_tokens = 0` nên toàn bộ 8,000 token tĩnh (`system + policy + tools`) phía sau đều bị vô hiệu hóa cache.
   - Trong mô phỏng 10 đơn hàng, layout ổn định trước đạt **9 hit / 1 miss (90%)**, còn "order ID lên đầu" chỉ đạt **2 hit / 8 miss (20%)** (chỉ hit khi trùng đúng mã đơn cũ). Vì vẫn bật cache breakpoint, mỗi lần miss hệ thống vẫn ghi nguyên prefix mới vào cache và **trả thêm 25%–100% write premium**, khiến tổng chi phí còn **đắt hơn cả khi không bật cache**.
3. **Sau khi cache, output chiếm bao nhiêu phần cost và đòn bẩy tiếp theo là gì?**
   - Với Sonnet 5.5 (8,000 prefix, 200 suffix, 500 output, hit rate 80%): tổng cost là `$0.01004/req`, trong đó output (500 token × `$10/MTok` = `$0.00500`) chiếm **49.8%** (~**1/2** tổng chi phí, tăng từ 23.4% trước khi cache).
   - **Đòn bẩy tiếp theo:** tập trung tối ưu chi phí output — dùng **routing/cascade** sang model rẻ hơn (Haiku) cho tác vụ dễ, yêu cầu **output súc tích / structured output** kèm `max_tokens` hợp lý (hạn chế reasoning token thừa), và dùng **Batch API (-50%)** cho các workload không cần realtime.
4. (tuỳ chọn) Chưa thực hiện thí nghiệm trên `llama.cpp` trong phạm vi bài tập offline này.

## Bài 5 · Semantic-cache trap

1. **Ở ngưỡng `0.85`, false-hit rate là bao nhiêu và hậu quả là gì?**
   - Ở ngưỡng `0.85` không có guard: có **8 hits**, trong đó **7 false hits** → **false-hit rate = 87.5% (~88%)**. Khi bật `entity_guard`: còn **1 hit, 0 false hits**.
   - **Hậu quả cho khách hàng:** hệ thống trả nhầm trạng thái đơn hàng, thông tin hoàn tiền, phí ship hoặc lịch sử đặt hàng của **người khác** — vừa sai nghiệp vụ (gây bức xúc, khiếu nại, tăng chi phí CSKH), vừa tiềm ẩn **sự cố rò rỉ dữ liệu cá nhân (PII/privacy breach)** khi lộ thông tin đơn hàng/SĐT giữa các khách hàng.
2. **Vì sao tăng ngưỡng lên `0.95` không phải là lời giải tốt?**
   - Ở `0.95`, số hit giảm về **0 hits / 0 false hits**: không còn false hit nhưng cũng **triệt tiêu luôn toàn bộ true hit (paraphrase)** (cặp paraphrase cao nhất chỉ đạt `0.924`, thậm chí thấp hơn cặp near-miss `SALE50` vs `SALE20` đạt `0.930`).
   - Kết quả là semantic cache mất hoàn toàn tác dụng tiết kiệm chi phí (hit rate = 0%), trong khi vẫn tốn chi phí tính embedding và tra cứu vector DB cho mỗi request.
3. **Entity guard dựa trên chữ số sẽ bỏ sót loại khác biệt nào?**
   - **Phủ định / đảo nghĩa:** "được" vs "không được", "có" vs "không", "đã" vs "chưa", "trước" vs "sau".
   - **Thực thể không chứa chữ số:** tên sản phẩm, tên tỉnh/thành phố ("Hà Nội" vs "TP.HCM"), hạng thành viên ("Vàng" vs "Bạc"), tên ngân hàng, hoặc ngày tháng viết bằng chữ ("thứ hai" vs "chủ nhật", "hôm nay" vs "ngày mai").
   - **Ngữ cảnh người dùng / trạng thái theo thời gian (stateful/user-scoped):** cùng một câu "Đơn hàng gần nhất của tôi đâu?" của hai user khác nhau hoặc cùng một user ở hai thời điểm khác nhau có cùng tập entity rỗng nhưng đáp án khác nhau.
4. (tuỳ chọn) Với embedding thật (như Gemini embedding), cả paraphrase lẫn near-miss đều có cosine similarity rất cao; đặc biệt các câu near-miss có cấu trúc giống hệt nhau và chỉ khác vài ký tự số/mã đơn thường đạt similarity **xấp xỉ 0.96–0.99**, thậm chí còn cao hơn paraphrase. Vì vậy bẫy near-miss **không hề nhẹ đi mà vẫn rất nghiêm trọng** — buộc phải có lớp bảo vệ (chỉ cache FAQ/stateless, phân tách cache theo `tenant/user_id`, kết hợp entity/slot guard).

## Bài 6 · Log sampling

1. **Mức giảm volume đo được và lý do thấp hơn "10–100×" trên slide:**
   - Đo được: từ `50,000` log giảm còn `8,538` log (**giảm 5.9×**, giữ lại 17.1%), giữ trọn **98/98 ERROR** (100%), giảm chi phí 1M log/ngày (4 KB/log) từ **`$2.10/ngày` xuống `$0.36/ngày`**.
   - **Vì sao thấp hơn 10–100×:** trong dữ liệu giả lập, tỷ lệ trace rơi vào diện `must_keep_trace` khá cao — **567/5,000 trace (11.3%)** do cộng gộp 5% WARN, 2% ERROR, 3% chậm >10s và 1% cost >\$1 — và mỗi trace đó bị giữ 100% toàn bộ 10 log (`5,670` log). Chỉ riêng nhóm này đã giới hạn mức giảm tối đa dưới `8.8×`; cộng thêm ~`2,868` log (10% INFO, 1% DEBUG) từ các trace bình thường nên còn `5.9×`. Ở production ổn định (tỷ lệ lỗi/WARN/slow thấp <1–2% và DEBUG chiếm tỷ trọng lớn hơn), mức giảm mới đạt 10–100×.
2. **Vì sao dùng chung một `bucket(trace_id)` thay vì tung đồng xu riêng cho từng log?**
   - Một request của AI agent gồm nhiều bước nối tiếp nhau (plan → tool call → retry → trả lời). Nếu tung đồng xu độc lập cho từng log (10%), mỗi trace chỉ còn rải rác 1–2 dòng rời rạc, **không thể ghép lại thành luồng thực thi hoàn chỉnh để debug**.
   - Dùng hash nhất quán theo `trace_id` đảm bảo **trace-level consistency**: trace nào được chọn (ví dụ top 1% có cả INFO + DEBUG, top 10% có đủ mọi bước INFO) sẽ giữ trọn vẹn chuỗi các bước của trace đó.
3. **Head sampling sẽ bỏ sót gì đối với hai luật "chậm >10s" và "cost >\$1"?**
   - Head sampling phải quyết định giữ/bỏ **ngay khi request mới bắt đầu** — lúc đó chưa biết tổng số vòng lặp, độ trễ cuối cùng hay tổng token/cost của cả agent loop.
   - Do đó head sampling sẽ **bỏ sót ~90–99% các trace chậm >10s và các trace đội chi phí >\$1** (những outlier nguy hiểm nhất cho SLO và ngân sách FinOps), cũng như bỏ sót các trace chỉ phát sinh `ERROR/WARN` ở các bước sau của vòng lặp.
4. **Cách chỉnh policy để đội debug xem được pattern request bình thường mà không vỡ ngân sách:**
   - **Tách metrics/structured summary khỏi raw logs:** giữ 100% bản ghi tóm tắt nhẹ (1 dòng JSON nhỏ/trace hoặc metric Prometheus/OpenTelemetry cho latency, token, tool name, status — rất rẻ) thay vì giữ 10 dòng raw log nặng 4 KB/dòng.
   - **Dynamic / targeted sampling theo ngữ cảnh:** giữ mức mặc định thấp (vd 1–5% INFO, 0.1–1% DEBUG), kết hợp **stratified sampling** (đảm bảo mỗi `feature`/`tenant` đều có mẫu đại diện), bật **debug-on-demand** theo header/user/feature cụ thể trong thời gian ngắn, và áp **quota/rate-limit** số lượng log index mỗi phút để khóa trần chi phí.

## Bài 7 · Cut-validation gate

1. **Ứng viên rẻ nhất và lý do bị loại:**
   - Rẻ nhất là **`100% Haiku 5.5`** (`cut_haiku_only.json`), giảm **-94%** cost (p95 latency `1900 ms`, p95 TTFT `300 ms`).
   - Vẫn bị loại với 2 mã lỗi: **`eval_below_min`** (`0.818 < 0.900`) và **`eval_regression`** (giảm `0.102` so với baseline `0.920`, vượt trần `0.020`). Ứng viên duy nhất **PASS** là `cascade Haiku → Sonnet, ngưỡng 0.6` (`eval 0.905`, p95 latency `3900 ms`, p95 TTFT `700 ms`, giảm **-76%** cost).
2. **Cách giữ phần lớn khoản tiết kiệm của `scale-to-zero` mà vẫn qua SLO TTFT:**
   - `cut_scale_to_zero.json` giữ nguyên eval (`0.920`, giảm `-17%` cost) nhưng FAIL **`latency_p95`** (`9400 ms > 4000 ms`) và **`ttft_p95`** (`8900 ms > 800 ms`) do cold start ban đêm.
   - **Giải pháp:** dùng **API fallback trong lúc cold start** — khi cụm self-hosted đang ở 0 replica, gateway chuyển ngay request ban đêm sang API pay-per-token (đảm bảo TTFT < 800 ms) đồng thời kích hoạt warm-up bất đồng bộ nếu lưu lượng tăng trở lại; kết hợp **scheduled pre-warming** trước giờ cao điểm để tránh lạnh máy vào buổi sáng.
3. **Vì sao gate phải FAIL khi cost không giảm (`cut_prefix_order_id_first.json`)?**
   - Ứng viên "đặt order ID lên đầu" đạt cả eval (`0.920`) lẫn latency/TTFT nhưng **làm cost tăng +11%** (do miss cache liên tục mà vẫn trả write premium), bị chặn bởi mã lỗi **`no_savings`**.
   - Một thay đổi FinOps luôn kéo theo độ phức tạp và rủi ro vận hành; nếu không tạo ra tiết kiệm thực sự (hoặc vô tình làm đắt hơn vì cấu hình sai), gate phải tự động FAIL để chặn sớm thay vì để cấu hình lỗi lọt lên production.
4. **Gắn script vào đâu trong quy trình và ai được quyền override?**
   - **Vị trí gắn:** làm **blocking check trong CI/CD** trước khi merge/deploy mọi thay đổi liên quan đến model, ngưỡng router/cascade, cấu trúc prompt/cache, hoặc autoscaling; đồng thời chạy lại trên kết quả **shadow/canary** trước khi đẩy 100% traffic production.
   - **Quyền override:** không cho cá nhân tự bỏ qua; chỉ cho phép **override có thời hạn và có audit log** khi được đồng phê duyệt bởi **Engineering/SRE Lead và Product Owner** (ví dụ trong tình huống khẩn cấp cần cắt tải hoặc sự cố ngân sách).
