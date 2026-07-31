---
title: "Tự đánh giá"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong thời gian thực tập tại **FCAJ** từ **15/6/2026** đến **14/8/2026**, tôi có cơ hội học thêm kiến thức mới, luyện tập những gì đã học ở trường và áp dụng vào môi trường làm việc thực tế.  
Dự án chính của tôi là **triển khai hệ thống RAG để trả lời các câu hỏi đa bước bằng bộ dữ liệu HotpotQA**. Qua dự án này, tôi hiểu rõ hơn về **dịch vụ AWS, hệ thống RAG, viết tài liệu kỹ thuật, Hugo, GitHub Actions và cách sửa lỗi trong quá trình làm việc**.

Về tác phong, tôi cố gắng hoàn thành công việc có trách nhiệm, tuân thủ nội quy thực tập và trao đổi với mentor, đồng nghiệp khi cần hỗ trợ hoặc góp ý.

Dưới đây là phần tự đánh giá của tôi trong kỳ thực tập:

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| --- | --- | --- | --- | --- | --- |
| 1 | **Kiến thức và kỹ năng kỹ thuật (AWS & RAG)** | Tôi hiểu và sử dụng được các dịch vụ AWS quan trọng như EC2, S3, IAM và VPC endpoints. Tôi cũng xây dựng và triển khai được pipeline RAG cho câu hỏi đa bước trên HotpotQA. | ✅ | ☐ | ☐ |
| 2 | **Khả năng học hỏi** | Tôi học thêm các dịch vụ và công cụ mới như S3 Metadata, Cost Categories, Glue, Amplify, Cognito và Hugo trong thời gian ngắn, sau đó áp dụng vào blog và dự án. | ✅ | ☐ | ☐ |
| 3 | **Chủ động** | Tôi chủ động thử nhiều cách truy xuất dữ liệu cho dự án RAG và tự sửa các lỗi GitHub Pages như baseURL, canonifyURLs và đường dẫn ảnh. | ✅ | ☐ | ☐ |
| 4 | **Trách nhiệm** | Tôi hoàn thành worklog hằng tuần, nội dung workshop, bài blog và theo dõi các đầu việc chính của dự án RAG. | ✅ | ☐ | ☐ |
| 5 | **Kỷ luật** | Tôi nhìn chung vẫn theo đúng tiến độ hằng tuần, nhưng một vài worklog và bài blog còn hoàn thành sát hạn. | ☐ | ✅ | ☐ |
| 6 | **Tinh thần cải thiện** | Tôi tiếp thu góp ý từ mentor và dùng góp ý đó để cải thiện pipeline RAG, cũng như sửa lỗi build hoặc lỗi theme của Hugo. | ✅ | ☐ | ☐ |
| 7 | **Giao tiếp** | Tôi có thể trình bày công việc qua báo cáo, blog và worklog, nhưng vẫn cần luyện tập thêm để báo cáo trực tiếp với mentor ngắn gọn, rõ ý và có thứ tự hơn. | ☐ | ☐ | ✅ |
| 8 | **Làm việc nhóm** | Tôi phối hợp với mentor và các bạn thực tập sinh trong workshop kết nối hybrid S3 và các buổi review blog. | ✅ | ☐ | ☐ |
| 9 | **Thái độ làm việc** | Tôi tuân thủ nội quy thực tập và giao tiếp lịch sự với mentor, đồng nghiệp và cộng đồng AWS Study Group. | ✅ | ☐ | ☐ |
| 10 | **Giải quyết vấn đề** | Tôi đã tự sửa một số lỗi kỹ thuật như ảnh avatar sai định dạng, lỗi build GitHub Actions và lỗi trong pipeline RAG. | ✅ | ☐ | ☐ |
| 11 | **Đóng góp cho dự án/team** | Tôi đóng góp một pipeline RAG chạy được, nội dung blog và tài liệu workshop có thể dùng lại làm tài liệu tham khảo. | ✅ | ☐ | ☐ |
| 12 | **Tổng thể** | Tôi hoàn thành các mục tiêu chính của kỳ thực tập, tạo ra sản phẩm kỹ thuật cụ thể và tiến bộ ở hầu hết các tiêu chí. | ✅ | ☐ | ☐ |

### Cần cải thiện

* Cải thiện tính kỷ luật bằng cách chia đều thời gian làm worklog, workshop và blog, thay vì hoàn thành gần sát hạn.
* Cải thiện kỹ năng giao tiếp bằng cách chuẩn bị phần cập nhật tiến độ ngắn gọn và rõ ràng hơn, đặc biệt khi báo cáo trực tiếp với mentor.

### Đóng góp cá nhân

**Mức độ tự thực hiện**

* Tôi không chỉ sao chép một template có sẵn. Tôi tự thiết kế và code các phần chính của pipeline RAG, bao gồm chia nhỏ tài liệu, tạo chỉ mục, tìm nội dung liên quan, lên kế hoạch các bước truy xuất và sinh câu trả lời.
* Tôi đã tùy chỉnh dự án ở một số điểm:
  * **Thêm tính năng:** Tôi thêm Query Decomposition, tức là tách một câu hỏi phức tạp thành các câu hỏi nhỏ hơn, và Adaptive Hop Planner, tức là quyết định bước tìm kiếm tiếp theo dựa trên thông tin đã tìm được.
  * **Thêm dịch vụ:** Tôi dùng Amazon S3 Vectors làm nơi lưu vector cho bản triển khai và xây dựng backend FastAPI với các endpoint kiểm tra trạng thái và khởi động trước.
  * **Xử lý dữ liệu:** Tôi tự xử lý một phần dữ liệu validation của HotpotQA và tự tạo cả chỉ mục BM25 lẫn chỉ mục vector, thay vì dùng dữ liệu đã xử lý sẵn.
  * **Đánh giá kết quả:** Tôi xây dựng luồng đánh giá bằng điểm Exact Match và F1 theo cách chấm của HotpotQA, thay vì chỉ thử vài câu hỏi mẫu.

**Nhìn lại ngắn gọn**

* **Khó khăn chính:** Hạn chế lớn nhất là hạ tầng. Vì dự án chỉ dùng AWS Free Tier và không có GPU, bước reranking chạy quá chậm khi triển khai thực tế. Vì vậy, tôi phải tắt reranker ở bản deploy.
* **Cách xử lý:** Tôi thêm hướng chạy dự phòng. Khi reranker bị tắt, hệ thống vẫn hoạt động bằng cách giữ thứ hạng từ hybrid retrieval, tức là kết hợp tìm kiếm theo từ khóa và tìm kiếm theo vector.
* **Hướng cải thiện:** Nếu sau này có GPU instance hoặc dịch vụ inference được quản lý sẵn, tôi sẽ bật lại reranking để cải thiện chất lượng ngữ cảnh trước khi sinh câu trả lời.
