PHÂN TÍCH VÀ LỰA CHỌN PROMPT LẶP TỐI ƯU HÓA THUẬT TOÁN FIBONACCI

1. Đáp án lựa chọn

Phương án được lựa chọn là: B.

2. Giải thích lý do lựa chọn phương án B

Phương án B là lựa chọn tối ưu nhất vì cung cấp đầy đủ thông tin kỹ thuật cần thiết để AI hiểu rõ vấn đề hiệu năng và đưa ra giải pháp phù hợp.

Nội dung prompt:

"Hàm fib đệ quy trên có độ phức tạp O(2^N), gây treo hệ thống khi n = 50. Hãy tối ưu lại hàm này sử dụng kỹ thuật Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization) để đưa độ phức tạp thời gian về O(N) và độ phức tạp không gian O(1) hoặc O(N). Giữ nguyên kiểu trả về long."

Ưu điểm:

2.1. Xác định chính xác nguyên nhân vấn đề

Prompt chỉ rõ:

* Hàm hiện tại sử dụng đệ quy.
* Độ phức tạp thời gian là O(2^N).
* Khi n = 50 hệ thống có thể chạy rất chậm hoặc treo.

Điều này giúp AI hiểu được vấn đề nằm ở thuật toán chứ không phải ở cú pháp hay cách viết mã.

2.2. Chỉ định rõ kỹ thuật cần sử dụng

Prompt yêu cầu:

* Dynamic Programming (DP).
* Tabulation hoặc Memoization.

AI không cần suy đoán giải pháp mà sẽ tập trung vào hướng tối ưu đúng yêu cầu.

2.3. Đưa ra mục tiêu hiệu năng cụ thể

Prompt quy định:

* Time Complexity: O(N).
* Space Complexity: O(1) hoặc O(N).

Đây là những tiêu chí đo lường rõ ràng giúp AI tạo ra lời giải có chất lượng cao hơn.

2.4. Giữ nguyên ràng buộc kỹ thuật

Prompt yêu cầu:

"Giữ nguyên kiểu trả về long."

Điều này đảm bảo phiên bản tối ưu vẫn tương thích với mã nguồn hiện tại và không làm thay đổi giao diện hàm.

2.5. Thể hiện đúng kỹ thuật Iterative Prompting

Người dùng đã:

* Nhận kết quả ban đầu từ AI.
* Đánh giá điểm yếu của lời giải.
* Phản hồi bằng các yêu cầu cụ thể hơn.
* Ép AI cải thiện thuật toán.

Đây chính là quy trình Prompt lặp (Iterative Prompting).

3. Lý do loại trừ phương án A

Phương án A:

"Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."

Nhược điểm:

* Không chỉ rõ nguyên nhân là do độ phức tạp O(2^N).
* Không nêu mục tiêu hiệu năng cần đạt.
* Không yêu cầu sử dụng Dynamic Programming.
* Không có ràng buộc về kiểu dữ liệu.
* AI có thể đưa ra nhiều phương án khác nhau như vòng lặp, cache thủ công hoặc thậm chí giải pháp chưa tối ưu.

Do đó kết quả sinh ra không ổn định và phụ thuộc vào suy đoán của AI.

4. Lý do loại trừ phương án C

Phương án C:

"Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."

Nhược điểm:

* Tập trung vào Parallel Stream thay vì giải quyết gốc rễ của vấn đề.
* Thuật toán đệ quy Fibonacci vẫn có độ phức tạp O(2^N) dù chạy song song.
* Parallel Processing không làm thay đổi bản chất thuật toán.
* Có thể còn làm tăng chi phí quản lý luồng (thread overhead).
* Không đáp ứng yêu cầu tối ưu về mặt thuật toán.

Ví dụ:

Một thuật toán tệ với độ phức tạp O(2^N) khi chạy song song vẫn là O(2^N).

Do đó đây không phải hướng tối ưu đúng đắn.

5. Kết luận

Phương án B là lựa chọn tốt nhất vì:

* Chỉ rõ nguyên nhân gây chậm.
* Đưa ra thông số độ phức tạp hiện tại và mục tiêu cần đạt.
* Chỉ định chính xác kỹ thuật Dynamic Programming.
* Đưa ra ràng buộc kỹ thuật cụ thể.
* Thể hiện đúng tinh thần của Iterative Prompting trong việc liên tục tinh chỉnh yêu cầu để nhận được lời giải tối ưu hơn.

Vì vậy, đáp án đúng là: B.
