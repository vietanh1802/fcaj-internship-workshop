---
title: "Worklog Tuần 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---


### Mục tiêu tuần 3:

* Hiểu cách giám sát một workload trên AWS bằng Amazon CloudWatch: metric, log và alarm.
* Học cách biến một alarm thành thông báo mà con người thật sự nhận được, thông qua Amazon SNS.
* So sánh các phương án phân phối nội dung cho frontend sau này và ghi lại phương án phù hợp với dự án.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                          | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 4   | - Tìm hiểu CloudWatch: <br>&emsp; + Metric, namespace và **dimension** <br>&emsp; + Log group & log stream <br>&emsp; + Alarm, ngưỡng và chu kỳ đánh giá                          | 24/06/2026   | 24/06/2026      |                                            |
| 5   | - **Thực hành:** tạo alarm cho `CPUUtilization` của EC2, gắn đúng dimension `InstanceId`, và đẩy log của instance vào một log group trên CloudWatch                                | 25/06/2026   | 25/06/2026      |                                            |
| 6   | - Tìm hiểu Amazon SNS: topic, subscription, luồng xác nhận <br> - **Thực hành:** nối alarm vào một SNS topic và xác nhận subscription email chạy thông suốt                        | 26/06/2026   | 26/06/2026      |                                            |
| 2   | - Tìm hiểu access log có cấu trúc (định dạng JSON) và vì sao log phân tích được tốt hơn log dạng văn bản tự do <br> - So sánh Amazon CloudFront + S3 với một dịch vụ hosting được quản lý cho frontend tĩnh | 29/06/2026   | 29/06/2026      |                                            |
| 3   | - Dựng một dashboard nhỏ gộp metric của compute và của request <br> - Review công việc trong tuần cùng mentor                                                                      | 30/06/2026   | 30/06/2026      |                                            |


### Kết quả đạt được tuần 3:

* Nắm được mô hình CloudWatch một cách bài bản, đặc biệt là điểm: **một alarm chỉ có ý nghĩa khi được gắn vào dimension trỏ tới tài nguyên thật**. Alarm đặt trên metric tổng hợp thì không canh cái gì cụ thể cả; alarm gắn đúng `InstanceId` hoặc `ApiId` mới là bằng chứng cho thấy đúng hệ thống đó đang được giám sát. Nhận thức này chi phối cách cấu hình alarm của dự án ở tuần 8.

* Thực hành trọn chuỗi cảnh báo chứ không chỉ mỗi alarm: metric → ngưỡng → alarm đổi trạng thái → SNS topic → subscription email đã xác nhận. Subscription chưa xác nhận thì thông báo âm thầm không tới nơi — nên học điều này trên tài nguyên thử nghiệm tốt hơn là phát hiện lúc đang có sự cố.

* Học cách xuất access log dạng **JSON** thay vì văn bản tự do, để sau này lọc và tổng hợp được theo trường như mã trạng thái, route, độ trễ thay vì phải bóc tách thủ công.

* So sánh CloudFront + S3 với dịch vụ hosting nối thẳng Git cho frontend tương lai, và ghi lại đánh đổi: CloudFront kiểm soát chi tiết hơn nhưng phải tự ráp bucket, distribution, chứng chỉ và origin access policy; còn dịch vụ được quản lý cho sẵn build-on-push, TLS và CDN mà không cần cấu hình tay. Với một frontend SPA cỡ demo thì phương án được quản lý là lựa chọn tương xứng — quyết định này được áp dụng ở tuần 8.

* Rút ra quan điểm: giám sát là một phần của sản phẩm bàn giao, không phải thứ gắn thêm sau khi hệ thống đã chạy.
