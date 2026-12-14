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

1. 
2. 
3. 

## Bài 3 · Routing & cascade theo Pareto

1. 
2. 
3. 
4. 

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
