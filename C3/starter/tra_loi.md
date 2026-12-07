# Trả lời bài C3: Bảng trường hợp cho bộ lọc sắp đến hạn

- **A 09:00 07/12**: Kiểm tra trường hợp ban ngày có đủ việc hạn hôm nay (`T2`), hạn ngày mai (`T4`, `T6`), việc đã xong hôm nay (`T5`) và việc quá hạn (`T1`) nhằm bắt các lỗi quên kiểm tra `!t.done`, chỉ lấy hôm nay hoặc chỉ lấy ngày mai.
- **B 05:00 07/12**: Thử vào lúc sáng sớm trước 07:00 giờ Việt Nam để bắt lỗi lấy ngày theo giờ UTC (lúc này theo UTC vẫn là ngày 06/12 nên sẽ trả nhầm `T1,T2` thay vì `T2,T4,T6`).
- **C 09:00 31/12**: Thử vào ngày cuối tháng và cuối năm để bắt lỗi tính ngày mai bằng cách cộng 1 trực tiếp vào số ngày (`2026-12-32`) hoặc sai khi chuyển tháng/năm khiến bỏ sót `T7` (`2027-01-01`).
- **D 23:59 08/12**: Thử tại ranh giới cuối ngày khi chỉ có việc hạn hôm nay (`T4`, `T6`) để kiểm tra hàm không bị trượt sang ngày tiếp theo khi so sánh mốc giờ và loại đúng các việc quá hạn (`T1`, `T2`).
- **E 09:00 10/12**: Thử ở ngày không có việc nào có hạn hôm nay hoặc ngày mai để kiểm tra kết quả rỗng `''` và bảo đảm việc không có ngày hạn (`T8` với `due: null`) không bị lọt vào kết quả.
