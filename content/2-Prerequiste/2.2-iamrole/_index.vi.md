---
title : "Tạo IAM Role"
date: "2025-07-11"
weight : 2 
chapter : false
pre : " <b> 2.2 </b> "
---

### Tạo IAM Role

Trong bước này chúng ta sẽ tiến hành tạo IAM Role.

1. Truy cập vào [giao diện quản trị dịch vụ IAM](https://console.aws.amazon.com/iamv2/)
2. Ở thanh điều hướng bên trái, click  **Roles**.  
3. Click **Create role**.
![role](/images/2.prerequisite/2.2.1.png)


1. Click **Custom trust policy**  
 Sửa lại với đoạn code sau 
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Effect": "Allow",
			"Principal": {
				"Service": "billingreports.amazonaws.com"
			},
			"Action": "sts:AssumeRole"
		}
	]
}
Sau đó bấm next 

  + Click **Next**.  

![role1](/images/2.prerequisite/2.2.2.png)

5. Trong **Add permissions**.
  + Kiểm tra phải có các policy: **AmazonS3ReadOnlyAccess**, **AWSGlueServiceRole**, **AthenaFullAccess**, **AmazonSNSFullAccess**, **AmazonEventBridgeFullAccess**.
  + Click **Next.**

![createpolicy](/images/2.prerequisite/2.2.3.jpg)

6. Đặt role name là ```CostDetectionLambdaRole```, sau đó chọn **Create role**.
  + Click **Create Role**.

![createpolicy](/images/2.prerequisite/2.2.4.jpg)
  ![createpolicy](/images/2.prerequisite/2.2.5.jpg)
7. Tạo thành công.  


  ![createpolicy](/images/2.prerequisite/2.2.6.jpg)
