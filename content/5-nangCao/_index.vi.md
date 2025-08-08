---
title : "Triển khai nâng cao"
date: "2025-07-11"
weight : 5 
chapter : false
pre : " <b> 5. </b> "
---
#### **Mục tiêu:**
- Tự động chạy phát hiện bất thường hàng ngày/tuần.
- Gửi cảnh báo (email hoặc log) nếu phát hiện bất thường.
- Tùy chọn: Triển khai trên AWS (Lambda hoặc EC2) để chạy tự động.
  
1.	ở bước này bạn bạn sẽ viết code để có thể đọc file ở
 mục **data/mock_aws_cost_data.csv**
  và sau đó sẽ log các bất thường vào **file logs/anomaly_log.txt**.

- Bước đầu phải tạo file và thư mục như hình sau:
![VPC](/images/5.fwd/5.1.png)

Chú thích: 
- Thư mục data: sẽ chứa các dữ liệu từ thư mục trước mà bạn đã tạo ở các bước trước
- log : sẽ chứa các kết quả bất thường hằng ngày và từ đó bạn sẽ làm cơ sở để gửi kết quả bất thường về gmail
- src: chỉ để chứa và sửa lại các hàm 
- run.py sẽ là nơi :  Đọc file dữ liệu mới.
- Gọi mô hình phát hiện bất thường (từ src/detect_anomaly.py).
- Log các bất thường vào file logs/anomaly_log.txt.
-  (Tùy chọn) Gửi email cảnh báo.

**2. Đoạn code của sur:** 
   ![VPC](/images/5.fwd/5.2.png)
3. Đoạn code của **run.py** ![VPC](/images/5.fwd/5.3.png)
4. Sau khi chạy **run.py** thì kết quả sẽ được đưa về **tệp log**  ![VPC](/images/5.fwd/5.4.png)
   