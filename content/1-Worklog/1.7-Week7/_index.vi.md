---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---


### Mục tiêu tuần 7:

* Ánh xạ từng thành phần của pipeline sang đúng dịch vụ AWS phù hợp, thay vì mặc định chọn serverless.
* Dựng artifact offline một lần trên môi trường có GPU và đưa lên S3 theo đúng layout mà dịch vụ online nạp được trực tiếp.
* Dựng tầng phục vụ trên EC2 bằng IAM role thay vì access key, và đặt HTTPS phía trước.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                          | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 4   | - So sánh phương án dịch vụ cho từng thành phần và ghi lại lý do lựa chọn: EC2 thay vì Lambda (mô hình embedding và corpus phải nằm sẵn trong RAM giữa các request), Amazon S3 Vectors thay vì tự vận hành vector database, API Gateway để chấm dứt TLS | 22/07/2026   | 22/07/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - **Thực hành:** dựng artifact offline trên Colab GPU: <br>&emsp; + Chuẩn hoá HotpotQA về `corpus.jsonl` / `eval.jsonl` <br>&emsp; + Tách parent/child chunk (500 ký tự, chồng lấn 100) <br>&emsp; + Dựng BM25 index bằng `bm25s` <br>&emsp; + Sinh embedding cho child chunk bằng `BAAI/bge-m3` (1024 chiều) <br> - Upload cây artifact lên `s3://aws-rag-bucket-vanh1234/rag/` | 23/07/2026   | 23/07/2026      |                                            |
| 6   | - **Thực hành:** tạo vector bucket `rag-vectors-vanh1234` và index (`float32`, 1024 chiều, `cosine`), sau đó nạp các batch `put_vectors_*.json` qua `PutVectors` | 24/07/2026   | 24/07/2026      |                                            |
| 2   | - **Thực hành:** khởi tạo EC2 (`t3.xlarge`) với instance profile `rag-ec2-runtime-role`, gán Elastic IP, chạy FastAPI dưới `systemd` với service `aws-rag-api` <br> - Đóng hoàn toàn cổng 22, quản trị máy chủ qua AWS Systems Manager Session Manager | 27/07/2026   | 27/07/2026      |                                            |
| 3   | - **Thực hành:** đặt API Gateway HTTP API trước instance, mỗi route một integration riêng, cấu hình CORS ở cả API Gateway lẫn FastAPI <br> - Review tiến độ cùng mentor | 28/07/2026   | 28/07/2026      |                                            |


### Kết quả đạt được tuần 7:

* Chọn EC2 cho tầng phục vụ với lý do rõ ràng: pipeline phải giữ `BAAI/bge-m3` và toàn bộ corpus trong bộ nhớ giữa các request — điều mà cold start và giới hạn thời gian chạy của Lambda không đáp ứng được.

* Dựng xong artifact offline trên môi trường GPU và đưa lên S3 theo layout mà bộ nạp online đọc trực tiếp — dịch vụ online chỉ nạp artifact dựng sẵn, không bao giờ chunk hay embed lại lúc chạy.

* Lưu hơn 8.000 vector embedding trong Amazon S3 Vectors mà không phải tự vận hành vector database; index được chốt ở 1024 chiều và khoảng cách `cosine` để khớp với cách vector đã được chuẩn hoá.

* Chạy backend mà không có access key nào nằm trên máy chủ: instance profile `rag-ec2-runtime-role` cấp credential tạm thời qua IMDSv2, phạm vi chỉ đọc S3 và truy vấn S3 Vectors.

* Loại bỏ hoàn toàn SSH — cổng 22 luôn đóng, quản trị đi qua Session Manager và để lại bản ghi phiên có thể kiểm toán.

* Cố định địa chỉ bằng Elastic IP để integration của API Gateway không trỏ sai host sau mỗi lần khởi động lại instance.
