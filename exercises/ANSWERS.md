# Bài làm Ngày 27 · FinOps

Họ tên: Hồ Anh Tú
Mã sinh viên: 2A202603811

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Haiku rẻ hơn Sonnet 20 lần mỗi call ($0.0005 so với $0.0100), nhưng đắt hơn 3.93 lần mỗi ticket được agent giải quyết ($0.6486 so với $0.1652). Chi phí chuyển người xử lý chiếm $45/$45.40 = 99.1% tổng chi phí của B.
2. Gọi h là chi phí escalation mỗi ticket. A và B hòa vốn khi (3.20 + 8h)/92 = (0.40 + 30h)/70, tức h ≈ $0.08509.
3. Số request và giá mỗi token không tính đến số call lặp, tỷ lệ giải quyết và chi phí chuyển người xử lý. B chỉ giải quyết 70/100 ticket, so với 92/100 của A, nên rẻ mỗi call vẫn đắt mỗi ticket được giải quyết.

## Bài 2 · Visibility & attribution

1. Trong spend prod đã gán tenant, acme cao nhất: $0.1320, chiếm 40.8%. Nhóm `(untagged)` là $0.0270, chiếm 8.3%; cần quy thuộc khoản này trước khi kết luận chính xác chi phí của từng tenant.
2. Gateway kiểm `user_id`, `feature`, `model` trước khi gửi provider: lấy user và model từ xác thực/cấu hình, feature từ tuyến gọi đã đăng ký; tự điền từ nguồn đáng tin cậy khi thiếu, chỉ từ chối nếu không xác định được. Hiện spend prod thiếu tag bắt buộc là $0.01875/$0.32375 = 5.8%; luật này đưa tỷ lệ đó về 0 mà không chặn request có thể bổ sung tag hợp lệ.
3. Bắt đầu bằng showback để tenant đối chiếu số liệu trước khi tính phí. Rủi ro là thiếu động lực giảm chi phí vì chưa thu tiền; đồng thời 8.3% spend prod chưa gán tenant phải được xử lý trước chargeback.

## Bài 3 · Routing & cascade theo Pareto

1. Gate 90% chọn ngưỡng 0.6: resolution 90.5%, $0.001994/resolved; tiết kiệm 75.64% so với gọi thẳng Sonnet ($0.008186/resolved).
2. Với `human_cost_usd=1.5`, ngưỡng tối ưu trong tập quét chuyển từ 0.6 lên 1.0, đạt 98.3% resolution và $0.034536/resolved. Chi phí xử lý ticket sai khiến tăng tỷ lệ giải quyết đáng giá hơn số call Sonnet tăng thêm.
3. Ở ngưỡng 1.0, cascade tốn $0.008595/resolved, cao hơn baseline Sonnet $0.008186/resolved, vì 100% ticket trả cả call Haiku và Sonnet.
4. Trước production, kiểm trên tập ticket thực độc lập, gồm các nhóm độ khó và tenant; đo độ tin cậy confidence, tỷ lệ giải quyết, chi phí chuyển người xử lý và p95 độ trễ. Ngưỡng 0.6 chỉ đạt 90.5% trên tập eval giả lập.

## Bài 4 · Prompt caching

1. Hit rate hòa vốn Sonnet là 20.8% với TTL 5 phút, 51.3% với TTL 1 giờ. Chọn TTL 1 giờ khi prefix được dùng lại sau 5 phút và hit rate đo được đủ bù write premium 2×.
2. Đưa order ID lên đầu khiến khóa prefix thay đổi theo đơn. Trong 10 request, layout này có 2 hit/8 miss, còn prefix ổn định trước có 9 hit/1 miss; mỗi miss vẫn trả phí ghi cache.
3. Với hit rate 80%, output tốn $0.005/$0.01004 ≈ 49.8% chi phí request. Đòn bẩy tiếp theo là giảm output token trong khi giữ chất lượng; cache hiện giảm chi phí từ $64,200 xuống $30,120/tháng ở 100,000 request/ngày.
4. Chưa chạy thí nghiệm tùy chọn trên llama.cpp, nên chưa có số đo hit rate hoặc time-to-first-token thực tế cho hai layout.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng 0.85 có 7 false hit trên 8 hit: 87.5% (script in 88%). Khách có thể nhận thông tin hay thao tác của mã đơn, số điện thoại hoặc mã giảm giá khác. Entity guard còn 1 hit, 0 false hit.
2. Ngưỡng 0.95 có 0 hit trên 16 cặp, nên tuy không có false hit, cache cũng không còn tiết kiệm trên tập này.
3. Entity guard chỉ bắt từ chứa chữ số; nó có thể bỏ sót khác biệt phủ định như “có”/“không”, ngày tháng viết bằng chữ hoặc điều kiện khác không đổi entity.
4. Chưa đo embedding thật vì bài chạy offline. Paraphrase có điểm cao hơn có thể tăng true hit, nhưng phải đo lại false-hit rate trên cùng tập gắn nhãn để biết bẫy near-miss nhẹ hay nặng hơn.

## Bài 6 · Log sampling

1. Giữ 8,538/50,000 log, giảm 5.9 lần. Mức này thấp hơn 10–100× vì giữ toàn bộ các trace có WARN/ERROR, chậm trên 10 giây hoặc cost trên $1, mỗi trace gồm 10 log.
2. Dùng cùng `bucket(trace_id)` để quyết định nhất quán cho cả trace, giữ chuỗi bước đủ để debug; chọn độc lập từng log có thể làm mất các bước liên quan.
3. Chỉ biết latency trên 10 giây hoặc cost trên $1 khi trace đã hoàn tất. Head sampling có thể bỏ trace trước lúc biết nó là outlier; tail sampling giữ được cả hai loại.
4. Tăng tạm thời tỷ lệ INFO/DEBUG cho một tenant hoặc khoảng thời gian cần điều tra, kèm giới hạn event/ngày và theo dõi chi phí. Policy hiện tại giữ 98/98 ERROR; với 1 triệu log/ngày, 4 KB/log, chi phí giảm từ $2.10 xuống $0.36/ngày.

## Bài 7 · Cut-validation gate

1. 100% Haiku rẻ nhất: $0.00049/resolved, giảm 94%, nhưng FAIL vì eval 0.818 thấp hơn mức tối thiểu 0.90 và giảm 0.102 so với baseline 0.920, quá mức cho phép 0.02.
2. Scale-to-zero giữ eval 0.920 và giảm cost 17%, nhưng p95 latency 9,400 ms > SLO 4,000 ms, p95 TTFT 8,900 ms > SLO 800 ms. Giữ một replica ấm trong giờ có lưu lượng, hoặc khởi động trước giờ cao điểm và chỉ scale-to-zero khi thực sự vắng; đo lại SLO và khoản tiết kiệm.
3. Layout order ID lên đầu có cost $0.00910/resolved, cao hơn baseline khoảng 11%, nên FAIL `no_savings` dù eval 0.920 và latency/TTFT đều đạt SLO. Gate cắt chi phí phải đòi cost giảm thật.
4. Chạy gate trong CI trước khi đổi router/cache hoặc triển khai cấu hình; chỉ người chịu trách nhiệm chất lượng và vận hành được override có ghi lý do, thời hạn và phương án rollback. Trong bốn ứng viên, chỉ cascade ngưỡng 0.6 PASS: eval 0.905, p95 latency 3,900 ms, p95 TTFT 700 ms, giảm cost 76%.
