Đáp án lựa chọn

Phương án B

Giải thích

Phương án B là lựa chọn tối ưu nhất vì prompt cung cấp đầy đủ thông tin về nguyên nhân gây ra vấn đề, yêu cầu rõ ràng về thuật toán cần sử dụng và các ràng buộc kỹ thuật cần đảm bảo.

Cụ thể, prompt đã chỉ rõ:

Thuật toán đệ quy hiện tại có độ phức tạp O(2^N).
Hệ thống bị treo khi tính Fibonacci với n = 50.
Yêu cầu sử dụng Quy hoạch động (Dynamic Programming) bằng Tabulation hoặc Memoization.
Mục tiêu cần đạt là độ phức tạp thời gian O(N).
Ràng buộc về độ phức tạp không gian là O(1) hoặc O(N).
Giữ nguyên kiểu trả về long.

Nhờ đó AI được định hướng chính xác và có thể tạo ra lời giải tối ưu mà vẫn đảm bảo tính tương thích với mã nguồn hiện có.

Lý do loại trừ các phương án còn lại
Phương án A

Prompt quá chung chung, chỉ yêu cầu "viết lại bằng thuật toán khác tối ưu hơn". AI không biết cần sử dụng kỹ thuật nào và cũng không có ràng buộc cụ thể về độ phức tạp thời gian hay không gian. Điều này dễ dẫn đến việc AI sinh ra nhiều cách cài đặt khác nhau mà chưa chắc đạt được hiệu năng mong muốn.

Phương án C

Việc sử dụng Java Stream API hoặc xử lý song song không giải quyết được bản chất của vấn đề. Thuật toán đệ quy Fibonacci vẫn có độ phức tạp O(2^N), nên dù chạy song song thì số lượng phép tính dư thừa vẫn rất lớn. Cách tiếp cận này làm code phức tạp hơn nhưng không mang lại hiệu quả tối ưu bằng việc sử dụng Dynamic Programming.