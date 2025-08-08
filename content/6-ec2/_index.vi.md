+++
title = "Python lên EC2 cảnh báo Gmail vs crontab "
date = 2024-07-11
weight = 6
chapter = false
pre = "<b>6. </b>"
+++




#### Triển khai mã Python lên máy chủ EC2 và gửi email cảnh báo Gmail mỗi ngày bằng crontab.


Tạo thư mục như sau :

cost_anomaly_project/
- ├── run.py
- ├── detect_anomaly.py
- └── mock_aws_cost_data.csv
1. Đoạn code sau sẽ cho gửi gmail về nếu phát hiện chi phí bất thường ở file .csv

![code](/images/6.Gmail/6.1.png)
2. Sau đó text thử có gửi gmail về máy không 
   
- Chạy file run.py 

![code](/images/6.Gmail/6.2.png)
- Kết quả đã gửi gmail thành công !
 ![code](/images/6.Gmail/6.3.png)

3. Code đã hoàn thiện đã gửi mail được bây giờ chúng ta sẽ up lên ec2 và tạo tự động gửi mail vào hằng ngày 
- 	Bước đầu tạo tạo EC2-> Instances ->Launch an instance
- Tại link ```https://console.aws.amazon.com/ec2/```
- Các thông số để mặt định 
 ![code](/images/6.Gmail/6.4.png)
- Sau đó đợi để tạo máy chủ EC2
 ![code](/images/6.Gmail/6.5.png)
- Quá trình tạo hoàn tất 
- Note lại địa chỉ ipv4 ở ec2 
- **Của tôi** là 44.212.0.215
- Note lại key của ec2 vừa tạo sau đó chúng ta sẽ dùng git dể kết nối ec2 
- **Lưu ý phải lưu thư mục key vào đúng thư mục của run.py bạn đang làm.** 

![code](/images/6.Gmail/6.6.png)
4. Ở thư mục bạn đang code dùng git bash tại đó 
- Sau đó chạy lệnh chmod 400 trieukey.pem
- Thay trieukey.pem bằng key của bạn 
- Giải thích vì sao dùng lệnh vậy: vì chỉ chủ sỡ hữu mới được được file để bảo mật 
- Tiếp theo dùng lệnh ```ssh -i “trieukey.pem” ec2-user@your-server.amazonaws.com``` **(Lưu ý :Thay tên của key của bạn và ipv4 cua EC2 để kết nối )**
- Để kết nối với máy chủ EC2
- Sau đó nhập **yes** để kết nối
![code](/images/6.Gmail/6.7.png)
Kết quả kết nối đã thành công 
5. Sau đó tiếp tục chạy các lệnh sau :
   - ```sudo yum update -y```
   - ```sudo yum install python3 -y```
   - ```pip3 install --upgrade pip```
   - ```pip3 install pandas matplotlib```
   - ![code](/images/6.Gmail/6.8.png)
   - ![code](/images/6.Gmail/6.9.png)
Cài đặt hoàn tất các thư viện 
6. Tiếp theo chúng ta sẽ up run.py lên EC2
  - up run.py lên máy chủ EC2 
  - ```scp -i trieukey.pem run.py ec2-user@44.212.0.215:~```
  - Thay key cũng như ipv4 của bạn 
![code](/images/6.Gmail/6.10.png)
- Tiếp tục vs file detect_anomaly.py
  ![code](/images/6.Gmail/6.11.png)
- Tiếp tục vs file moc_aws_cost_data. csv
  ![code](/images/6.Gmail/6.12.png)

7. Sau khi up hết các file lên EC2 thì chúng ta sẽ chạy thử trên EC2
   - 	Chúng ta sẽ kết nối lại với máy EC2 với dòng lệnh ```ssh -i “trieukey.pem” ec2-user@your-server.amazonaws.com```
   -  Sau đó chạy với câu lệnh ```python3 run.py```
    ![code](/images/6.Gmail/6.13.png)
   - Kết quả hiển thị đã thành công gửi gmail, hãy vào gmail check
 ![code](/images/6.Gmail/6.14.png)