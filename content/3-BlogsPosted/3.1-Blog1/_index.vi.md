---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Amazon S3 Annotations: Metadata Có Thể Cập Nhật Và Truy Vấn Theo Từng Object

![Bài viết đã đăng trên nhóm Facebook AWS Study Group VN](/images/BlogsPosted/blog1.png)
*Đã đăng lên nhóm Facebook AWS Study Group VN.*

Amazon S3 vốn đã lưu nhiều thông tin cơ bản về object, ví dụ như kích thước, storage class, tags và user-defined metadata. Những cơ chế này hữu ích, nhưng với các workload dữ liệu và AI hiện nay, mỗi file thường cần đi kèm nhiều ngữ cảnh hơn.

Ví dụ, sau khi một tài liệu, hình ảnh, audio hoặc video được xử lý, hệ thống có thể tạo ra OCR text, transcript, bản tóm tắt, entity được trích xuất, nhãn phân loại, kết quả kiểm duyệt, cờ phát hiện PII hoặc trạng thái xử lý. Nếu toàn bộ thông tin này nằm trong một database riêng, ứng dụng phải tự giữ database đó đồng bộ với object trong S3.

Amazon S3 Annotations đưa ra một cách tiếp cận khác: lưu các phần metadata có tên riêng ngay cùng với object version mà chúng mô tả. Các metadata này có thể được cập nhật riêng và có thể được đưa vào S3 Metadata để phục vụ truy vấn hoặc phân tích.

## 1. Ý tưởng chính

Một annotation là một phần metadata có tên, được gắn với một phiên bản cụ thể của S3 object. Giá trị của annotation có thể là văn bản thường hoặc dữ liệu có cấu trúc như JSON, XML hay YAML.

Với một video, các annotation có thể được tổ chức như sau:

```text
videos/documentary-2026.mp4
├── media_details
├── transcript
├── ai_summary
├── moderation
└── license_info
```

Trong ví dụ này, `media_details` có thể lưu định dạng và độ phân giải, `transcript` lưu nội dung lời thoại, `ai_summary` lưu phần tóm tắt do AI tạo, `moderation` lưu kết quả kiểm duyệt, còn `license_info` lưu thông tin bản quyền.

Điểm quan trọng là mỗi annotation được quản lý độc lập. Pipeline tạo transcript có thể cập nhật transcript mà không cần sửa file video gốc và cũng không ảnh hưởng đến metadata do pipeline khác tạo ra.

Annotations cũng lưu được metadata chi tiết hơn tags. Mỗi object version có thể có tối đa 1.000 annotations, và mỗi annotation có thể có dung lượng tối đa 1 MiB. Vì vậy, tính năng này phù hợp hơn với các kết quả xử lý có nhiều thông tin.

## 2. Annotations khác gì tags và metadata cũ?

S3 đã có nhiều cơ chế metadata khác nhau, và annotations không nhằm thay thế tất cả các cơ chế đó.

### System-defined metadata

Đây là metadata do S3 tự quản lý, như kích thước object, storage class và thời điểm tạo. Nó mô tả object nhưng không dùng để lưu dữ liệu tùy chỉnh của ứng dụng.

### User-defined metadata

Loại này phù hợp với một lượng nhỏ thông tin được truyền vào khi upload object. Tuy nhiên, dung lượng bị giới hạn và khi muốn thay đổi thường phải ghi lại object.

### Object tags

Tags phù hợp với các tác vụ vận hành như access control, lifecycle rules và cost allocation. Tags chỉ là các cặp key-value ngắn và số lượng trên mỗi object version cũng bị giới hạn.

### S3 Annotations

Annotations phù hợp khi metadata lớn hơn, có cấu trúc, được cập nhật sau khi upload hoặc cần dùng cho AI và analytics. Ví dụ gồm transcript, kết quả OCR, entity extraction, kiểm duyệt nội dung, trạng thái xử lý và thông tin bản quyền.

Có thể hiểu ngắn gọn như sau: tags giúp quản lý object, còn annotations giúp ứng dụng hiểu object chứa gì và đã được xử lý như thế nào.

## 3. Truy vấn metadata trên toàn bucket

Gắn metadata vào từng object là hữu ích, nhưng nhiều hệ thống cần tìm kiếm trên hàng nghìn hoặc hàng triệu object. Ví dụ, một team có thể cần tìm tất cả video đã được duyệt theo một ngôn ngữ cụ thể, hoặc tất cả tài liệu có thông tin nhạy cảm nhưng chưa được review.

Khi annotations được kết nối với S3 Metadata, AWS có thể đưa các annotation đó vào một bảng Apache Iceberg. Các công cụ như Amazon Athena có thể truy vấn bảng này mà không cần mở từng object.

```text
S3 object -> annotations -> S3 Metadata -> Athena / Iceberg tools -> application
```

Điều này đặc biệt hữu ích cho AI agent và công cụ xử lý dữ liệu. Thay vì đọc từng file một cách mù mờ, hệ thống có thể lọc trước theo loại tài liệu, ngôn ngữ, trạng thái xử lý, độ nhạy cảm hoặc các trường annotation khác.

Một yêu cầu như:

> Tìm các phim xếp hạng PG, có phụ đề tiếng Tây Ban Nha và phát hành trong năm 2023.

có thể được chuyển thành truy vấn metadata trước khi ứng dụng đọc file video thật.

## 4. Khi nào nên dùng S3 Annotations?

S3 Annotations phù hợp khi metadata:

* gắn trực tiếp với một S3 object;
* chi tiết hơn mức object tags có thể đáp ứng;
* có cấu trúc như JSON, XML hoặc YAML;
* được tạo ra hoặc cập nhật sau khi upload;
* cần được tìm kiếm trên phạm vi cả bucket;
* cung cấp ngữ cảnh cho công cụ phân tích hoặc AI agent.

Một số ví dụ thường gặp:

* **Xử lý tài liệu bằng AI:** OCR text, phân loại, trích xuất entity, phát hiện PII, trạng thái review.
* **Thư viện media:** transcript, phụ đề, tóm tắt, kết quả kiểm duyệt, thông tin bản quyền.
* **Data pipeline:** phiên bản schema, kiểm tra chất lượng dữ liệu, trạng thái xử lý và lineage.

Tuy vậy, annotations không thay thế mọi nơi lưu metadata. Tags vẫn phù hợp hơn cho lifecycle và access policy. Database riêng vẫn cần thiết khi metadata có quan hệ phức tạp, cần giao dịch chặt chẽ hoặc cần cập nhật với độ trễ rất thấp.

## 5. Một số điểm cần chú ý

Trước khi dùng S3 Annotations, cần lưu ý một vài điểm:

* annotations gắn với object version, nên mỗi version có thể có annotation khác nhau;
* S3 Metadata phù hợp với khám phá và phân tích dữ liệu hơn là cập nhật giao dịch tức thời;
* dung lượng annotation được tính theo mức giá S3 Standard;
* dung lượng tối đa không có nghĩa là nên nhồi thật nhiều dữ liệu vào mọi object;
* cần kiểm tra kỹ hành vi khi copy object, bật replication hoặc dùng versioning nếu hệ thống yêu cầu metadata luôn đồng bộ.

Nói cách khác, annotations rất hữu ích nhưng vẫn cần được thiết kế với mô hình dữ liệu rõ ràng.

## Kết luận

Amazon S3 Annotations giúp ứng dụng lưu ngữ cảnh chi tiết gần với object mà nó mô tả. Thay vì đưa mọi transcript, kết quả OCR, trạng thái xử lý hoặc kết quả kiểm duyệt sang một hệ thống khác, pipeline có thể gắn trực tiếp các thông tin đó vào S3 object version và truy vấn lại thông qua S3 Metadata.

Tính năng này nằm giữa object tags và một metadata database đầy đủ: chi tiết hơn tags, nhưng vẫn được quản lý cùng dữ liệu trong S3.

*Nguồn: AWS – Amazon S3 User Guide, "Annotating your objects"*

**Link tham khảo:** <https://docs.aws.amazon.com/AmazonS3/latest/userguide/annotations-overview.html>
