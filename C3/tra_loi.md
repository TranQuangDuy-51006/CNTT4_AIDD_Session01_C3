# Lý do chọn từng hàng trong bảng trường hợp

- **A 09:00 07/12**: kiểm tra việc lọc cả hôm nay và ngày mai đồng thời loại bỏ việc đã hoàn thành (`T5`).
- **B 10:00 08/12**: Kiểm tra trường hợp ngày mai (09/12) không có việc nào đến hạn, chỉ còn các việc hạn hôm nay (`T4,T6`).
- **C 05:00 07/12**: Kiểm tra lúc sáng sớm trước 07:00 để bắt lỗi hàm lấy ngày theo giờ UTC (bị lùi về 06/12 nên ra nhầm `T1,T2`).
- **D 12:00 31/12**: Kiểm tra ngày cuối tháng/cuối năm để bắt lỗi tính ngày mai bằng cách cộng `1` vào số ngày (`2026-12-32`), khiến bỏ sót việc `T7` hạn `2027-01-01`.
