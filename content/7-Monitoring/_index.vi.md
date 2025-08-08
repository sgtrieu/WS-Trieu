+++
title = "Monitoring setup "
date = 2024-07-11
weight = 7
chapter = false
pre = "<b>7. </b>"
+++



#### Monitoring setup cho dự án Cost Anomaly Detection with Machine Learning. 

Mục tiêu phần này là thiết lập quá trình giám sát tự động hằng ngày, gồm:
#### 🎯 Mục tiêu:
- Tự động chạy script run.py mỗi ngày.
- Ghi log lại mỗi lần chạy (thành công hoặc lỗi).
- Giữ cho hệ thống hoạt động ổn định, dễ kiểm tra lại khi có sự cố.
  
**1. Đầu tiên chúng ta sẽ tạo thư mục log vd: /logs**
- tạo thư mục log vào ec2 để chứa và ghi lại mỗi ngày 
- Đăng nhập vào ec2 bằng git như các bước trên sau đó chạy lệnh 
- mkdir -p ~/logs
- sau đó : ls 
- Để kiểm tra tất cả các thư mục cũng như file đã tạo xem đã có chưa 
![code](/images/7.mon/7.1.png)
**2. Sau đó sửa lại file run.py để có chức năng ghi vào file log mỗi khi báo cáo hằng ngày**
thêm code 
- them code sau :# ==== Ghi log ====

with open(log_file_path, "a") as f:

    f.write(f"[{datetime.now().strftime('%Y-%m-%d %H:%M:%S')}] {log_status}\n")

![code](/images/7.mon/7.2.png)

**3. Sau đó update file **run.py** để ghi vào file log hằng ngày** 
   
```scp -i "trieukey.pem" run.py ec2-user@18.234.207.57:~/```

đăng nhập vào lại ec2 :```ssh -i "trieukey.pem" ec2-user@18.234.207.57```

kiểm tra các thư mục lại lần nữa bằng : ```ls```

sau đó chạy: ```python3 run.py```

sau đó kiểm tra file log: ```cat ~/logs/anomaly_log.txt```

![code](/images/7.mon/7.3.png)
**4. Thiết lập tự động chạy hằng ngày bằng cron để giám sát tự động.**
   
Đâu tiên Mở crontab
  
Nếu chưa có thì cài như sau: 
- ```sudo yum install cronie -y```
 Khởi động dịch vụ cron:
- ```sudo systemctl start crond```
- ```sudo systemctl enable crond```
  
Kiểm tra lại cron đã hoạt động chưa
- ```systemctl status crond```
  
  Giờ thử lại lệnh: ```crontab -e```
![code](/images/7.mon/7.4.png)

sau đó hãy xát nhận đường dẫn của run.py bằng cách: ```realpath ~/run.py```
![code](/images/7.mon/7.5.png)

Mở trình soạn thảo crontab
crontab -e (nếu lần đầu dùng thì nhấn phím i để soạn)
Thêm dòng cron vào cuối file: ```0 9 * * * /usr/bin/python3 /home/ec2-user/run.py >> /home/ec2-user/run.log 2>&1```

- Nhấn Esc để thoát chế độ Insert
- Gõ :wq (gõ dấu hai chấm : trước) rồi nhấn Enter
- Bạn có thể kiểm tra đường dẫn Python bằng lệnh:
- which python3
- Nếu dùng nano:
- •	Nhấn Ctrl + O → Enter để lưu
- •	Nhấn Ctrl + X để thoát
![code](/images/7.mon/7.6.png)
Kiểm tra crontab đã lưu chưa: ```crontab -l```
![code](/images/7.mon/7.7.png)

Kiểm tra log lần chạy sau
- Sau khi đến đúng thời gian cron chạy (hoặc bạn có thể test tạm bằng cách chỉnh thời gian gần hiện tại), kiểm tra log bằng: ```cat ~/logs.txt``
  
Sau 14h hôm sau, bạn có thể xem log.


