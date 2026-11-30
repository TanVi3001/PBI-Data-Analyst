# Phân tích dashboard Power BI — Contoso

[![Power BI](https://img.shields.io/badge/Power%20BI-Data%20Analytics-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)

Dữ liệu hiển thị trong ảnh bao phủ 2007–2009, với bộ lọc Year và Channel đều chọn **All**. Các con số là giá trị được dashboard hiển thị và có thể thay đổi khi chọn bộ lọc. B = tỷ, M = triệu USD.

## 1. Overview — Tổng quan kinh doanh

![Overview](dashboard-snapshots/overview.png)

- Tổng doanh thu khoảng **3,25 tỷ USD**, lợi nhuận **1,87 tỷ USD**, biên lợi nhuận gộp **57,64%** và tỷ lệ trả hàng **0,92%**.
- KPI Achievement là **96,03%**, còn thiếu khoảng **3,97 điểm phần trăm** so với mục tiêu 100%.
- Kênh Store đạt khoảng **1.824,9 triệu USD**, chiếm khoảng **56%** tổng doanh thu; tiếp theo là Online (696,5 triệu), Reseller (446,1 triệu) và Catalog (281,6 triệu).
- Biểu đồ theo tháng cho thấy doanh thu và lợi nhuận biến động theo thời gian; cần xem riêng từng năm để tìm nguyên nhân và mùa vụ.
- Trong biểu đồ lợi nhuận sản phẩm, Proseware Projector 1080p DLP86 White dẫn đầu khoảng **34,6 triệu USD**.

## 2. Sales — Hiệu quả bán hàng

![Sales](dashboard-snapshots/sales.png)

- Các đường doanh thu và lợi nhuận biến động theo tháng; biểu đồ MoM giúp phát hiện tháng tăng hoặc giảm mạnh để điều tra thêm.
- Trong ngữ cảnh toàn bộ năm, thẻ hiển thị Sales Growth MoM **2,58%** và Profit Growth MoM **2,49%**. Cần kiểm tra công thức DAX và lọc một tháng cụ thể trước khi gọi đây là tăng trưởng của tháng gần nhất: giá trị tổng ở ngữ cảnh All có thể mang ý nghĩa khác.
- Cả bốn kênh đều thấp hơn KPI trên biểu đồ: Online **-1,07%**, Reseller **-1,56%**, Store **-4,97%**, Catalog **-7,96%**. Catalog lệch mục tiêu lớn nhất theo tỷ lệ; Store đáng chú ý vì có quy mô doanh thu lớn nhất.
- Nên phân tích thêm theo năm và kênh để xác định giai đoạn tạo ra chênh lệch, trước khi đề xuất hành động.

## 3. Product — Hiệu quả sản phẩm

![Product](dashboard-snapshots/product.png)

- Home Appliances dẫn đầu doanh thu khoảng **1.013,4 triệu USD**, tiếp theo là Computers **865,6 triệu USD** và Cameras and camcorders **704,1 triệu USD**. Ba nhóm này chiếm phần lớn doanh thu được hiển thị.
- Home Appliances cũng dẫn đầu lợi nhuận khoảng **568,9 triệu USD**; Computers đạt **499,7 triệu USD**, Cameras and camcorders **435,6 triệu USD**.
- Giá bán trung bình hiển thị **238,18 USD**, biên gộp **57,64%**, tỷ lệ trả hàng **0,92%**.
- Bảng sản phẩm cho thấy ba phiên bản Proseware Projector DLP86 có biên khoảng **66,7%**, trong khi một số máy giặt có biên khoảng **48–53%**. Cần xét thêm số lượng, giá vốn và điều kiện lọc khi so sánh.
- Treemap giúp nhận diện nhóm con đóng góp lớn; bảng chi tiết bổ sung doanh thu, lợi nhuận, số lượng và biên để đánh giá chất lượng doanh thu.

## 4. Geography — Hiệu quả theo địa lý

![Geography](dashboard-snapshots/geography.png)

- North America chiếm diện tích lớn nhất trong treemap doanh thu theo châu lục; Asia và Europe theo sau.
- Hoa Kỳ dẫn đầu doanh thu khoảng **1.843,5 triệu USD**, tiếp theo là Trung Quốc **432,4 triệu USD**, Đức **266,8 triệu USD** và Pháp **172,6 triệu USD**. Lợi nhuận Hoa Kỳ khoảng **1.065,1 triệu USD**.
- Bảng thành phố hiển thị Beijing khoảng **382,08 triệu USD**, North Harford **281,60 triệu USD** và Bethesda **256,06 triệu USD**. Đây là số liệu ở ngữ cảnh All trên ảnh, không khẳng định nguyên nhân chênh lệch.
- Mức tập trung cao ở Hoa Kỳ gợi ý cần theo dõi rủi ro phụ thuộc thị trường và so sánh hiệu quả giữa các quốc gia theo từng năm, kênh.

## Đọc và sử dụng

Mở `Project_Final_Exam.pbix` bằng Power BI Desktop. Các file Excel đi kèm là dữ liệu nguồn; nếu làm mới thất bại, cập nhật đường dẫn nguồn trong Power Query cho phù hợp với máy. Ảnh là snapshot tĩnh; dùng slicer trong file PBIX để phân tích tương tác. Tỷ lệ, cách tính và ý nghĩa chỉ tiêu cần đối chiếu DAX trong mô hình trước khi sử dụng để ra quyết định.
