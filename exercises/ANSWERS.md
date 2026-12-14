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

1. 
2. 
3. 
4. (tuỳ chọn)

## Bài 5 · Semantic-cache trap

1. 
2. 
3. 
4. (tuỳ chọn)

## Bài 6 · Log sampling

1. 
2. 
3. 
4. 

## Bài 7 · Cut-validation gate

1. 
2. 
3. 
4. 
