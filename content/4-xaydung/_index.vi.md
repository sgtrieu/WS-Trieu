---
title : "Xây dựng mô hình học "
date: "2025-07-11"
weight : 4 
chapter : false
pre : " <b> 4. </b> "
---

**Bước 1** tải : pip nếu chưa cài đặt
- Mở **Windowns PowerShell**
 copy:
```pip install pandas scikit-learn matplotlib seaborn```
![VPC](/images/4.s3/4.1.png)

- Tiếp tục lấy dữ liệu mẫu file .csv ở S3 ở bước trên
- Lưu ý: phải down **file .csv** (nó là chi phí của bạn sẽ là dữ liệu để tìm kiếm dữ liệu phát hiện chi phí bất thường, nếu tài khoản bạn không có chi phí phát sinh bất thường thì hãy sữ dụng dữ liệu mẫu của tôi ở bước sau)
![VPC](/images/4.s3/4.2.png)
- Dữ liệu mẫu 
- Lưu nó vào file note và đổi đuôi thành .csv để sử dụng

UsageDate	Service	UsageType	Cost

2025-07-01	AmazonEC2	BoxUsage:t3.micro	0.01

2025-07-02	AmazonEC2	BoxUsage:t3.micro	0.01

2025-07-03	AmazonS3	DataTransfer-Out-Bytes	5.00

2025-07-04	AmazonEC2	BoxUsage:t3.micro	0.01

2025-07-05	AmazonEC2	BoxUsage:t3.micro	1.50 ← bất thường

**Bước 2:** Lưu ý cài đặt ngôn ngữ python trước 

- Sau đó chạy code xây dựng mô hình phát hiện chi phí bất thường 

- Trong bước tiền xử lý dữ liệu, tôi sử dụng thư viện pandas để đọc và xử lý tập dữ liệu chi phí AWS từ file .csv. Trước tiên, tôi chuyển cột ngày "UsageDate" sang định dạng thời gian (datetime) nhằm phục vụ cho việc phân tích theo chuỗi thời gian. Sau đó, tôi sắp xếp dữ liệu theo thứ tự ngày tăng dần để mô hình học máy có thể hiểu đúng diễn biến chi phí theo thời gian. Đây là bước chuẩn bị quan trọng nhằm đảm bảo chất lượng dữ liệu đầu vào cho mô hình phát hiện bất thường.
- Đoạn code sau được viết bằng py 
- Phải để file **.csv** chung thư mục của đoạn code 
![VPC](/images/4.s3/4.3.png)
- sau đó chạy file py bạn sẽ thấy hiển thị biểu đồ với chi phí cao bất thường  
![VPC](/images/4.s3/4.4.png)
- **“Vì dữ liệu thật không sẵn có, tôi sử dụng dữ liệu mô phỏng tương tự Cost and Usage Report. Mô hình Isolation Forest được huấn luyện để phát hiện chi phí bất thường. Kết quả cho thấy mô hình có thể xác định được các điểm chi phí tăng đột ngột một cách hiệu quả.”**

#### **Kết luận:**
- Trong phần này,tôi đã xây dựng một mô hình học máy đơn giản sử dụng thuật toán Isolation Forest để phát hiện các điểm bất thường trong chi phí sử dụng dịch vụ AWS. Sau khi tiền xử lý và phân tích dữ liệu, mô hình đã được huấn luyện trên cột chi phí (Cost) và phát hiện ra một số điểm có dấu hiệu bất thường, cụ thể là những ngày có giá trị chi phí cao đột biến so với xu hướng thông thường.

- Mô hình hoạt động hiệu quả trên tập dữ liệu mẫu nhỏ, minh chứng qua biểu đồ trực quan hiển thị rõ ràng các điểm chi phí bất thường. Những điểm này có thể là dấu hiệu của việc sử dụng sai tài nguyên, bị rò rỉ chi phí, hoặc các hoạt động bất thường trong hệ thống.

- Việc áp dụng thuật toán học máy như Isolation Forest cho phép phát hiện sớm các chi phí không hợp lý mà không cần phải đặt ngưỡng thủ công, giúp tiết kiệm thời gian và nâng cao khả năng giám sát chi phí tự động. Kết quả bước đầu cho thấy hướng tiếp cận này là khả thi, hiệu quả, và có thể mở rộng thêm trong các hệ thống lớn hơn, với nhiều dịch vụ AWS hơn.

- Trong các phần tiếp theo, tôi sẽ tập trung vào việc tự động hóa cảnh báo, cải thiện độ chính xác mô hình, và tích hợp vào quy trình giám sát chi phí của doanh nghiệp một cách linh hoạt và hiệu quả hơn.
