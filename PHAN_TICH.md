Phân tích lỗi hàng yêu cầu hỗ trợ Tiki

Chạy tay mã cũ

Sau add YC01, waiting từ trái sang phải là [YC01]. Sau YC02 là [YC01, YC02]. Sau YC03 là [YC01, YC02, YC03]. add_urgent GAP1 dùng append nên thành [YC01, YC02, YC03, GAP1]. serve dùng pop lấy bên phải nên phục vụ GAP1, còn [YC01, YC02, YC03]. Lượt hai lấy YC03, còn [YC01, YC02]. Lượt ba lấy YC02, còn [YC01]. Hàng đang hoạt động như ngăn xếp LIFO, không phải hàng đợi FIFO.

GAP1 được phục vụ đầu tiên chỉ vì nó được thêm cuối và pop lấy cuối. Nếu thêm yêu cầu thường YC04 sau GAP1, waiting là [YC01, YC02, YC03, GAP1, YC04] và pop sẽ phục vụ YC04 trước, sai yêu cầu.

Cách sửa

Yêu cầu thường dùng append để xếp bên phải. Yêu cầu gấp dùng appendleft để đứng bên trái. Phục vụ dùng popleft để lấy bên trái. Với G1 rồi G2, deque là [G2, G1, ...], nên G2 được phục vụ trước; điều này đúng vì yêu cầu gấp đến sau được ưu tiên ở đầu hàng.

Khi waiting rỗng, serve trả None ngay và không ghi None vào recent. Vì recent chỉ lưu mã đã phục vụ, None không phải yêu cầu thật và không được xuất hiện trong danh sách gần nhất.

recent dùng deque(maxlen=3) và appendleft. Khi đã đủ ba mã, thêm mã thứ tư ở trái sẽ tự loại mã nằm ngoài cùng bên phải, tức mã cũ nhất trong ba mã. Nếu dùng append để thêm bên phải thì recent_list phải trả list(reversed(recent)) để hiển thị mới nhất trước.

Bốn bộ dữ liệu thử

Hàng rỗng: serve trả None, recent_list là [].

Chỉ có yêu cầu gấp G1, G2: phục vụ G2 rồi G1, sau đó None.

Phục vụ A, B, C, D, E: recent_list trả [E, D, C].

Thêm A, thêm gấp G, thêm B: hàng [G, A, B], phục vụ G rồi thêm C, hàng [A, B, C], phục vụ A; recent_list là [A, G] nếu trước đó chưa phục vụ mã nào khác.

Độ phức tạp

append cho yêu cầu thường là O(1), appendleft cho yêu cầu gấp là O(1), popleft phục vụ là O(1), và recent_list tạo danh sách tối đa ba phần tử nên O(1) theo kích thước cố định. Bộ nhớ của deque tăng O(n) theo số yêu cầu đang chờ và recent luôn tối đa O(1).

Kết quả sau khi sửa

Ba lượt đầu phục vụ GAP1, YC01, YC02. Sau khi thêm YC04, ba lượt tiếp theo là YC03, YC04, None. Ba yêu cầu gần nhất là YC04, YC03, YC02.

Kết luận

Deque phải được dùng như queue: thêm bên phải, lấy bên trái. Dùng appendleft cho yêu cầu gấp tạo ưu tiên đúng, còn kiểm tra rỗng trước popleft tránh IndexError và giữ màn hình tổng đài hoạt động ổn định.
