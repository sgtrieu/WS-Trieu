---
title : "Cost & Usage Report (CUR)"
date: "2025-07-11"
weight : 3
chapter : false
pre : " <b> 2.1 </b> "
---

#### Tạo **→ Cost & Usage Reports**
**Mục tiêu:** Thiết lập báo cáo chi phí tự động lưu vào S3 hàng ngày.

1.	Vào **Billing** → **Cost & Usage Reports.**
 
 Link: ```https://us-east-1.console.aws.amazon.com/billing/home#/reports```.

 + Bấm tạo report
  ![CUR](/images/2.prerequisite/2.3.1.png)
 



1. Tại phần Specify report details 
  + Report name : ```cur-cost-report```
  + Additional content tích vào : 
    - **Include resource IDs**
    - **Split cost allocation data**
- click next
  ![CUR](/images/2.prerequisite/2.3.2.png)

1. Lưu địa chỉ của bucket S3 vừa khỏi tạo ở **phần 2.1**

  ![CUR](/images/2.prerequisite/2.3.3.png)

4. Tại phần Set delivery options
  + Set delivery options : ```cur-data```
  + Report data time granularity tích vào : **Daily**
  + Report data integration: **Amazon Athena**
- click next
  ![CUR](/images/2.prerequisite/2.3.4.png)

5. Kiểm tra lại thông tin sau đó bấm tạo report 
![CUR](/images/2.prerequisite/2.3.5.png)

6. Khởi tạo thành công 
![CUR](/images/2.prerequisite/2.3.6.png)

7.	Sau khi khởi tạo thành công thì vào thư mục: **Amazon S3 -> Buckets -> aws-cost-usage-data-trieu**
- Kiểm tra xem đã có thư mục **cur-data/** chưa 
- Nó sẽ mất khoảng **1 ngày** để khởi tạo file nếu là lần đầu tiên sử dụng
- **Lưu ý :Tạo xong chúng ta có sẽ tiếp tục truy vấn thông qua Athena**
![CUR](/images/2.prerequisite/2.3.7.png)
