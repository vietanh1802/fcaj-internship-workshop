---
title: "Blog 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---

# Tối Ưu Chi Phí AWS: Không Chỉ Là Nhìn Vào Hóa Đơn

![Bài viết đã đăng trên nhóm Facebook AWS Study Group VN](/images/BlogsPosted/blog2.png)
*Đã đăng lên nhóm Facebook AWS Study Group VN.*

Khi chi phí cloud tăng, nhiều đội thường lập tức tìm resource không dùng, giảm cấu hình instance hoặc kiểm tra dịch vụ nào đang tốn tiền nhất. Những việc này có thể làm hóa đơn giảm, nhưng chưa chắc chứng minh workload đã được vận hành hiệu quả.

Tối ưu chi phí không đơn giản là làm AWS rẻ hơn. Nếu hệ thống rẻ hơn nhưng chậm hơn, kém ổn định hơn hoặc khó vận hành hơn, doanh nghiệp có thể phải trả giá ở chỗ khác. Mục tiêu hợp lý hơn là chi đúng mức cho giá trị mà workload tạo ra.

AWS Well-Architected Framework xem cost optimization là một việc cần diễn ra liên tục. Trước khi cắt giảm tài nguyên, đội ngũ nên hiểu:

* dịch vụ và workload nào đang tạo ra chi phí;
* ai là người phụ trách các resource đó;
* khoản chi này hỗ trợ kết quả kinh doanh nào;
* lượng tài nguyên hiện tại có còn phù hợp với nhu cầu thực tế không.

## 1. Hiểu tiền đang được dùng ở đâu

Một hóa đơn AWS có thể bao gồm nhiều account, môi trường, team và dịch vụ. Nếu chỉ nhìn con số cuối cùng, rất khó biết workload nào làm chi phí tăng và ai cần review.

Để chi phí rõ ràng hơn, resource cần có ngữ cảnh. Tags thường được dùng cho việc này, nhưng không phải là cách duy nhất. Cấu trúc account, AWS Cost Categories và billing reports cũng có thể giúp chia chi phí theo sản phẩm, team, môi trường hoặc đơn vị kinh doanh.

Ví dụ, cùng một database có thể liên quan đến:

* team thanh toán;
* tính năng checkout;
* môi trường production;
* cost center digital commerce.

Finance có thể muốn xem chi phí theo cost center, trong khi kỹ sư cần xem theo workload. Product owner lại có thể quan tâm chi phí của từng sản phẩm. Một mô hình phân bổ chi phí tốt nên hỗ trợ được nhiều góc nhìn như vậy.

Việc nhìn rõ chi phí không chỉ để làm báo cáo. Khi team biết phần mình phụ trách đang tốn bao nhiêu, họ có cơ sở để điều chỉnh trước khi hóa đơn trở thành vấn đề.

## 2. So sánh chi phí với kết quả tạo ra

Hóa đơn tăng không phải lúc nào cũng là dấu hiệu xấu. Nếu mức sử dụng tăng nhanh hơn chi phí, workload có thể đang hiệu quả hơn trước.

Ví dụ, một hệ thống tốn 100 USD để xử lý 10.000 giao dịch, tức 0,01 USD cho mỗi giao dịch. Tháng sau hệ thống tốn 120 USD nhưng xử lý 15.000 giao dịch. Tổng chi phí tăng, nhưng chi phí trên mỗi giao dịch giảm còn 0,008 USD.

Vì vậy, chi phí nên được đo cùng với kết quả. Tùy workload, có thể theo dõi:

* chi phí trên mỗi giao dịch;
* chi phí trên mỗi khách hàng;
* chi phí trên mỗi tài liệu được xử lý;
* chi phí trên mỗi đơn hàng hoàn tất.

Các chỉ số kỹ thuật như CPU, memory và request count vẫn quan trọng, nhưng chúng không tự thể hiện giá trị kinh doanh. Câu hỏi nên đặt ra là:

> Với số tiền đã chi, workload tạo ra được kết quả hữu ích nào?

## 3. Điều chỉnh tài nguyên theo mức sử dụng thật

Một lý do lớn để dùng cloud là khả năng thay đổi tài nguyên khi nhu cầu thay đổi. Tuy nhiên, lợi ích này chỉ xuất hiện khi team hiểu workload được dùng vào lúc nào và mức dùng thay đổi ra sao.

Development và testing environment là ví dụ dễ thấy. Nếu chỉ dùng trong giờ làm việc, việc để chúng chạy cả đêm và cuối tuần sẽ gây lãng phí. Lên lịch tắt ngoài giờ có thể giảm chi phí mà không ảnh hưởng đến ứng dụng.

Với production system, việc điều chỉnh cần cẩn thận hơn. Traffic có thể thay đổi theo giờ, theo mùa, theo chiến dịch hoặc theo số lượng người dùng. Nếu nhu cầu khá ổn định, scheduled scaling có thể tăng tài nguyên trước giờ cao điểm và giảm lại sau đó. Nếu traffic khó đoán, Auto Scaling có thể phản ứng theo các chỉ số như CPU, số request, độ sâu queue hoặc latency.

Mức sử dụng trung bình thấp không phải lúc nào cũng là lãng phí. Một số hệ thống cần năng lực dự phòng cho giờ cao điểm, mục tiêu sẵn sàng hoặc tình huống lỗi. Mục tiêu không phải là cấp ít tài nguyên nhất, mà là tránh hai thái cực:

* **over-provisioning:** trả tiền cho nhiều tài nguyên hơn mức workload cần;
* **under-provisioning:** tiết kiệm chi phí nhưng làm giảm hiệu năng hoặc độ ổn định.

## 4. Chi phí cần có người chịu trách nhiệm

Với hạ tầng truyền thống, việc mua phần cứng thường phải qua nhiều bước phê duyệt nên trách nhiệm khá rõ. Trên cloud, kỹ sư có thể tạo resource nhanh, và chi phí cũng có thể thay đổi nhanh theo.

Vì chi phí cloud liên quan đến nhiều quyết định khác nhau, không một team nào có đầy đủ toàn bộ thông tin. Finance hiểu ngân sách và dự báo. Engineering hiểu kiến trúc và đánh đổi kỹ thuật. Product và business team hiểu kế hoạch tăng trưởng và nhu cầu khách hàng.

Để tối ưu chi phí có hiệu quả, cần có người hoặc nhóm chịu trách nhiệm rõ ràng. Ở công ty nhỏ, có thể là một người kiêm nhiệm. Ở công ty lớn hơn, đó có thể là FinOps team hoặc một nhóm liên phòng ban.

Người hoặc nhóm phụ trách cần có:

* mục tiêu rõ ràng;
* dữ liệu chi phí đủ chi tiết;
* thời gian để review và hành động;
* cơ chế họp hoặc review định kỳ;
* sự hỗ trợ từ lãnh đạo.

Nếu không có ownership, cost optimization rất dễ trở thành việc ai cũng thấy quan trọng nhưng không ai làm đều đặn.

## 5. Đưa chi phí vào công việc kỹ thuật hằng ngày

Nhiều team chỉ chú ý đến chi phí khi hóa đơn tăng bất thường. Lúc đó, công việc trở thành phản ứng khẩn cấp: xóa resource không dùng, giảm instance size hoặc yêu cầu các team cắt chi phí nhanh.

Cách làm này có thể có tác dụng ngắn hạn, nhưng không phải cách quản lý cloud cost bền vững. Cách tốt hơn là nghĩ đến chi phí khi team:

* thiết kế workload mới;
* thay đổi kiến trúc;
* tạo môi trường thử nghiệm;
* release tính năng;
* chọn service hoặc pricing model.

Kỹ sư không cần trở thành chuyên gia tài chính. Họ chỉ cần đủ thông tin để hiểu quyết định kỹ thuật của mình ảnh hưởng đến chi phí ra sao và khi nào cần trao đổi với finance hoặc product owner.

Ví dụ, trước khi tăng cấu hình database, team nên tự hỏi vấn đề có thật sự do thiếu tài nguyên không, thay đổi này tốn thêm bao nhiêu, nó có cải thiện trải nghiệm người dùng hoặc kết quả kinh doanh không, và có lựa chọn nào đơn giản hơn không.

## 6. Review định kỳ nhưng cần thực tế

Dịch vụ AWS, lựa chọn giá và yêu cầu workload đều thay đổi theo thời gian. Một cấu hình phù hợp hôm nay có thể không còn phù hợp sau vài tháng, vì vậy việc review chi phí cần được thực hiện định kỳ.

Các workload tốn nhiều chi phí hoặc thay đổi nhanh nên được xem lại thường xuyên hơn workload nhỏ và ổn định. Tuy nhiên, tối ưu cũng cần thực tế. Chuyển dịch vụ hoặc đổi kiến trúc sẽ tốn thời gian triển khai, kiểm thử, đào tạo và có thể tạo thêm rủi ro vận hành.

Trước khi thay đổi, team nên ghi lại chi phí hiện tại và kết quả workload đang tạo ra. Sau khi thay đổi, đo lại cùng các chỉ số đó để xem việc tối ưu có thật sự hiệu quả không.

Cũng có lúc thiết kế rẻ nhất không phải lựa chọn tốt nhất ngay lập tức. Khi launch sản phẩm, migration hoặc thử nghiệm ý tưởng, team có thể chấp nhận cấp dư tài nguyên để đi nhanh hơn. Điều quan trọng là sau đó phải quay lại review, không để quyết định tạm thời trở thành lãng phí lâu dài.

## Kết luận

Tối ưu chi phí AWS bắt đầu từ việc hiểu chi phí, ownership, nhu cầu sử dụng và giá trị kinh doanh. Nó không chỉ là cắt resource mỗi khi hóa đơn tăng.

Khi chi phí được review thường xuyên và gắn với quyết định kỹ thuật, cost optimization trở thành một phần bình thường trong cách vận hành workload trên cloud, thay vì chỉ là hành động chữa cháy.

*Nguồn tham khảo: AWS Well-Architected Framework – Cost Optimization Pillar.*

**Link tham khảo:** <https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html>
