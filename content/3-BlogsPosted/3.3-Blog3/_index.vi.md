---
title: "Blog 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.3. </b> "
---

# Amazon Aurora DSQL: Tính Nhất Quán Mạnh Trong Cơ Sở Dữ Liệu Phân Tán

![Bài viết đã đăng trên nhóm Facebook AWS Study Group VN](/images/BlogsPosted/blog3.png)
*Đã đăng lên nhóm Facebook AWS Study Group VN.*

Cơ sở dữ liệu quan hệ phân tán thường phải cân bằng giữa hai mục tiêu khó đi cùng nhau: độ trễ thấp và tính nhất quán mạnh. Nếu mọi lần ghi đều phải đồng bộ chặt chẽ giữa nhiều Region, độ trễ có thể tăng cao. Nếu giảm phối hợp quá nhiều, người dùng lại có thể đọc phải dữ liệu chưa mới nhất.

Amazon Aurora DSQL được thiết kế cho các workload SQL phân tán, active-active, nơi ứng dụng cần cách làm việc quen thuộc với PostgreSQL nhưng vẫn muốn duy trì tính nhất quán mạnh trên nhiều vị trí. Điểm đáng chú ý nằm ở cách dịch vụ tách các nhiệm vụ của database thành nhiều thành phần riêng và dùng cơ chế kiểm tra xung đột tại thời điểm commit.

## 1. Kiến trúc được tách thành nhiều vai trò

Trong nhiều cơ sở dữ liệu quan hệ truyền thống, phần chạy truy vấn, xử lý giao dịch và lưu trữ thường gắn khá chặt với nhau. Aurora DSQL chọn cách tách các trách nhiệm này ra để từng lớp có thể mở rộng và phục hồi độc lập hơn.

- **Query Processor:** Lớp này nhận các câu lệnh SQL tương thích PostgreSQL và thực thi truy vấn. Query processor không giữ trạng thái lâu dài, nên có thể được tạo thêm hoặc thu hồi theo nhu cầu.
- **Adjudicator:** Lớp này kiểm tra một giao dịch có được commit an toàn hay không. Mỗi adjudicator phụ trách một dải khóa, và nhiều adjudicator có thể phối hợp nếu giao dịch chạm đến nhiều dải dữ liệu.
- **Journal:** Thành phần này ghi lại các giao dịch đã commit theo đúng thứ tự. Nó giúp đảm bảo durability và xác nhận rằng thao tác ghi đã được chấp nhận.
- **MVCC storage replicas:** Lớp lưu trữ giữ nhiều phiên bản dữ liệu, giúp giao dịch đọc lấy được snapshot nhất quán mà không cần chặn giao dịch ghi.

Vì các thành phần này được tách riêng, Aurora DSQL không đi theo mô hình một primary database instance xử lý toàn bộ thao tác ghi. Kiến trúc này hướng đến việc giảm phụ thuộc vào một điểm chính duy nhất và tăng khả năng sẵn sàng khi hạ tầng gặp sự cố.

## 2. Optimistic Concurrency Control

Một ý tưởng quan trọng trong Aurora DSQL là **Optimistic Concurrency Control (OCC)**. Thay vì khóa hàng dữ liệu trước khi xử lý, hệ thống cho phép giao dịch chạy trước và chỉ kiểm tra xung đột khi giao dịch chuẩn bị commit.

Cơ chế này được gọi là optimistic vì database giả định rằng phần lớn giao dịch sẽ không cùng sửa một dữ liệu tại cùng thời điểm. Một giao dịch đọc dữ liệu từ snapshot lúc nó bắt đầu. Khi commit, hệ thống kiểm tra xem có giao dịch khác đã thay đổi cùng dữ liệu sau snapshot đó hay không. Nếu không có xung đột, giao dịch được commit. Nếu có xung đột, giao dịch thất bại với lỗi serialization và ứng dụng cần retry.

Cách làm này tránh được deadlock và tình trạng một giao dịch lâu chặn các giao dịch khác. Tuy nhiên, ứng dụng cần xem retry là một phần bình thường của luồng xử lý, đặc biệt khi nhiều request cùng cập nhật một hàng dữ liệu.

Với database phân tán, hệ thống cũng cần cách đáng tin cậy để so sánh thời điểm giao dịch giữa nhiều máy. Aurora DSQL sử dụng các cơ chế đồng bộ thời gian của AWS để quyết định commit nhất quán ngay cả khi các node nằm ở nhiều vị trí khác nhau.

Aurora DSQL cung cấp strong snapshot isolation. Các giao dịch chỉ đọc thường có thể tiếp tục mà không cần chờ khóa ghi, vì chúng đọc từ một snapshot nhất quán thay vì cạnh tranh trực tiếp với writer.

## 3. Tương thích PostgreSQL nhưng vẫn có khác biệt

Aurora DSQL hỗ trợ hành vi SQL tương thích PostgreSQL trong nhiều trường hợp phổ biến, giúp lập trình viên quen PostgreSQL dễ tiếp cận hơn. Tuy nhiên, không nên xem nó đơn giản là "Aurora PostgreSQL chạy theo kiểu phân tán". Kiến trúc của dịch vụ khác, nên cũng có một số điểm cần tính trước khi thiết kế.

- **DDL bất đồng bộ:** Các thay đổi schema như `CREATE TABLE` hoặc `ALTER TABLE` có thể chạy nền. Điều này giúp giảm gián đoạn, nhưng ứng dụng cần xử lý phù hợp khi metadata schema được cập nhật.
- **Primary key rất quan trọng:** Dữ liệu được tổ chức theo dải khóa, nên primary key ảnh hưởng đến cách thao tác ghi được phân tán. Nếu chọn khóa không tốt, quá nhiều write có thể dồn vào một vùng.
- **Tích hợp IAM:** Việc xác thực có thể dùng AWS IAM, phù hợp với cách quản lý danh tính và quyền tập trung trong AWS.

AWS cũng tiếp tục cải thiện mức độ tương thích PostgreSQL theo thời gian, bao gồm các tính năng thường được yêu cầu như sequences và identity columns.

## 4. Thiết kế schema khi dùng OCC

Với OCC, xung đột được phát hiện ở cấp độ hàng dữ liệu. Vì vậy, thiết kế schema ảnh hưởng rất lớn đến hiệu quả của hệ thống.

Giả sử một hàng `account` chứa số dư, bộ đếm đăng nhập và thời điểm cập nhật cuối. Ba trường này có thể thuộc các hành động nghiệp vụ khác nhau, nhưng vì nằm trong cùng một hàng, nhiều giao dịch cập nhật các trường khác nhau vẫn có thể xung đột.

Do đó, ứng dụng nên tránh gom quá nhiều giá trị được cập nhật độc lập vào cùng một hàng thường xuyên bị ghi. Giao dịch cũng nên ngắn gọn, vì giao dịch mở càng lâu thì khả năng bị giao dịch khác commit trước và gây xung đột càng cao.

Một vấn đề khác là hot key hoặc hot key range. Nếu quá nhiều thao tác ghi tập trung vào cùng một dải khóa, hệ thống sẽ khó tận dụng lợi thế phân tán vì tải bị dồn vào một phần cụ thể.

## 5. Khi nào Aurora DSQL phù hợp?

Aurora DSQL phù hợp với workload cần dữ liệu quan hệ, khả năng hoạt động trên nhiều Region và tính nhất quán mạnh. Ví dụ có thể gồm hệ thống tài chính, nền tảng SaaS, leaderboard, ứng dụng xã hội hoặc backend microservices nơi người dùng ở nhiều khu vực cần nhìn thấy dữ liệu nhất quán.

Dịch vụ này có thể chưa phù hợp nếu ứng dụng phụ thuộc nhiều vào PostgreSQL extensions hoặc custom types chưa được hỗ trợ, hoặc nếu workload liên tục cập nhật cùng một hàng với tần suất rất cao. Trong trường hợp đó, tỷ lệ retry do OCC tạo ra có thể làm giảm lợi ích của kiến trúc.

Bài học chính là Aurora DSQL không chỉ là một lựa chọn database, mà còn ảnh hưởng đến cách thiết kế ứng dụng và schema. Team cần tính đến transaction, key design và retry logic ngay từ đầu.

## Kết luận

Aurora DSQL cho thấy một hướng tiếp cận của AWS với bài toán cũ trong database phân tán: cân bằng giữa hiệu năng, độ sẵn sàng và tính nhất quán. Bằng cách tách các thành phần database và kiểm tra xung đột khi commit, dịch vụ này có thể hỗ trợ workload phân tán có tính nhất quán mạnh trong khi vẫn giữ cho việc đọc dữ liệu hiệu quả.

Khi đánh giá Aurora DSQL, câu hỏi quan trọng không chỉ là dịch vụ có hỗ trợ SQL hay không. Điều cần xem thêm là access pattern, schema design và cách ứng dụng xử lý retry có phù hợp với mô hình hoạt động của Aurora DSQL hay không.

**Nguồn tham khảo:**
- <https://aws.amazon.com/blogs/database/concurrency-control-in-amazon-aurora-dsql/>
- <https://aws.amazon.com/blogs/database/dsql-sql-dialect-how-amazon-aurora-dsql-differs-from-single-instance-postgresql/>
- <https://aws.amazon.com/blogs/database/building-scalable-applications-on-amazon-aurora-dsql/>
- <https://aws.amazon.com/blogs/database/everything-you-dont-need-to-know-about-amazon-aurora-dsql-part-2-shallow-view/>
- <https://aws.amazon.com/rds/aurora/dsql/>
