---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---


### Mục tiêu tuần 2:

* Hiểu các dịch vụ lưu trữ và định danh cốt lõi của AWS: Amazon S3 và IAM.
* Hiểu các khái niệm mạng cơ bản với Amazon VPC và security group.
* Thực hành bảo mật tài nguyên theo nguyên tắc đặc quyền tối thiểu, và tìm cách quản trị máy chủ mà không phải mở SSH.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                              | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 4   | - Tìm hiểu Amazon S3: <br>&emsp; + Bucket & object, prefix như một quy ước đặt tên <br>&emsp; + Storage class <br>&emsp; + Versioning và Block Public Access <br> - **Thực hành:** tạo bucket, upload/download object, thiết kế layout prefix mà chương trình có thể đọc theo quy luật | 17/06/2026   | 17/06/2026      |                                            |
| 5   | - Tìm hiểu IAM: <br>&emsp; + User, group, role, instance profile <br>&emsp; + Policy, đặc quyền tối thiểu, và vì sao access key dài hạn nằm trên máy chủ là một rủi ro <br> - **Thực hành:** tạo IAM role với policy chỉ đọc, thu hẹp phạm vi và kiểm thử từ EC2 | 18/06/2026   | 18/06/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - Tìm hiểu VPC cơ bản: <br>&emsp; + VPC & subnet (public/private) <br>&emsp; + Route table & internet gateway <br>&emsp; + Security group và NACL                                                    | 19/06/2026   | 19/06/2026      |                                            |
| 2   | - **Thực hành:** dựng VPC có subnet public/private; tạo EC2 bên trong và kiểm soát truy cập vào bằng security group                                                                                  | 22/06/2026   | 22/06/2026      |                                            |
| 3   | - Tìm hiểu AWS Systems Manager Session Manager để thay cho SSH, và S3 Gateway endpoint cho kết nối riêng tư <br> - Review công việc trong tuần cùng mentor                                            | 23/06/2026   | 23/06/2026      |                                            |


### Kết quả đạt được tuần 2:

* Nắm được các khái niệm cốt lõi của S3, và quan trọng hơn là học được cách coi **layout prefix như một giao diện**: nếu key của object tuân theo quy luật đoán trước được thì dịch vụ đang chạy có thể tự tìm dữ liệu của mình mà không cần danh sách file hard-code. Ý tưởng này về sau trở thành nền tảng cho layout artifact ở tuần 7.

* Hiểu versioning trên S3 chính là lưới an toàn cho tình huống một bản build ghi đè lên object mà hệ thống đang phục vụ, và ghi lại đây là một bước cần làm cứng cho bucket của dự án.

* Hiểu IAM role và instance profile, đồng thời chốt một quyết định giữ nguyên tới cuối dự án: **ứng dụng sẽ không mang theo bất kỳ AWS access key nào**. Instance profile của EC2 cấp credential tạm thời qua instance metadata, nên không có key nào để lộ, để xoay vòng, hay lỡ tay commit lên Git.

* Dựng VPC với subnet public/private và kiểm soát lưu lượng bằng security group, phân biệt được security group (có trạng thái) với NACL (không trạng thái).

* Tìm hiểu Session Manager và quyết định đóng hoàn toàn cổng 22 trên máy chủ của dự án. Ngoài việc bớt một bề mặt tấn công, cách này còn loại bỏ luật security group kiểu "cho phép IP hiện tại của tôi" — thứ hỏng mỗi lần đổi mạng — và để lại bản ghi kiểm toán cho mọi phiên quản trị.

* Hình dung rõ cách lưu trữ, định danh và mạng phối hợp để bảo vệ một workload — đúng ba mảnh mà tuần 7 sẽ ráp lại thành bản triển khai thật.
