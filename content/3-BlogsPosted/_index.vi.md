---
title: "Các bài viết đã đăng"
date: 2026-07-31
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Bên cạnh dự án CloudHop RAG, nhóm em còn thực hiện ba bài viết kỹ thuật cho cộng đồng **AWS Study Group VN**. Mục tiêu là tìm hiểu thêm các chủ đề AWS ngoài phạm vi dự án chính, sau đó trình bày lại theo cách dễ theo dõi hơn cho người học.

Mỗi bài viết tập trung vào một mảng khác nhau trong AWS. Một bài nói về metadata cho S3 object, một bài nói về tối ưu chi phí cloud, và một bài giới thiệu ý tưởng kiến trúc phía sau cơ sở dữ liệu phân tán.

### [Blog 1 - Amazon S3 Annotations: Metadata Có Thể Cập Nhật Và Truy Vấn Theo Từng Object](3.1-Blog1/)

Bài đầu tiên giải thích về **Amazon S3 Annotations** và cách tính năng này giúp lưu metadata chi tiết hơn ngay bên cạnh S3 object.

Chủ đề này phù hợp với các luồng xử lý dữ liệu và AI, nơi mỗi file thường tạo ra thêm nhiều thông tin sau khi xử lý như OCR, transcript, bản tóm tắt, nhãn phân loại, trạng thái xử lý hoặc kết quả kiểm duyệt. Bài viết cũng chỉ ra sự khác nhau giữa annotations, tags và user-defined metadata, đồng thời giải thích cách annotations có thể hỗ trợ tìm kiếm thông qua S3 Metadata.

### [Blog 2 - Tối Ưu Chi Phí AWS: Không Chỉ Là Nhìn Vào Hóa Đơn](3.2-Blog2/)

Bài thứ hai nhìn **tối ưu chi phí AWS** như một phần của quá trình thiết kế và vận hành hệ thống, chứ không chỉ là việc kiểm tra ngân sách.

Nội dung tập trung vào việc xác định chi phí đến từ đâu, chi phí tạo ra kết quả gì cho doanh nghiệp, tài nguyên có đang phù hợp với nhu cầu thực tế không, ai chịu trách nhiệm theo dõi chi phí và vì sao cần review định kỳ. Qua đó, nhóm hiểu rằng một hệ thống cloud không chỉ cần chạy được, mà còn phải sử dụng tài nguyên hợp lý.

### [Blog 3 - Amazon Aurora DSQL: Tính Nhất Quán Mạnh Trong Cơ Sở Dữ Liệu Phân Tán](3.3-Blog3/)

Bài thứ ba giới thiệu **Amazon Aurora DSQL** và các ý tưởng về cơ sở dữ liệu phân tán phía sau dịch vụ này.

Bài viết trình bày cách Aurora DSQL tách riêng phần chạy truy vấn, kiểm tra giao dịch, ghi journal và lưu trữ. Ngoài ra, bài cũng giải thích cơ chế Optimistic Concurrency Control và vì sao thiết kế schema quan trọng khi có nhiều người cùng cập nhật dữ liệu.

Việc viết ba bài này giúp nhóm mở rộng góc nhìn về AWS và luyện tập cách biến nội dung kỹ thuật thành phần giải thích rõ ràng, có tính ứng dụng hơn.
