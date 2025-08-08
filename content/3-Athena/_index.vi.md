---
title : "Dữ liệu chi phí Amazon Athena"
date: "2025-07-11"
weight : 3 
chapter : false
pre : " <b> 3. </b> "
---


####  **PHÂN TÍCH DỮ LIỆU CHI PHÍ VỚI AMAZON ATHENA**

- Kết nối Athena tới dữ liệu trong bucket S3 mà bạn đã thiết lập ở phần 1.

1. Truy cập **AWS Management Console** và mở dịch vụ **Athena**.

![VPC](/images/3.connect/3.1.png)

2. Thiết lập nơi lưu query results (chỉ lần đầu)

•	Nhấn “Settings” 

•	Nhấn Manage

vào settings chọn manage để chọn chổ chứa s3 vừa tạo 

![VPC](/images/3.connect/3.2.png)

• copy Account ID
![VPC](/images/3.connect/3.3.png)

• setting chọn địa chỉ s3 vừa khởi tạo 

• Past id aws của bản thân 

• Tích chọn vào Assign bucket owner full control over query results

• sau đó bấm save. 

![VPC](/images/3.connect/3.4.png)

- lưu thành công 
![VPC](/images/3.connect/3.5.png)

3. Tạo database Athena
   
•	Vào tab Query Editor, chạy đoạn SQL sau:
sql

Sao chép:
```CREATE DATABASE cost_usage_db;```
![VPC](/images/3.connect/3.6.png)

4. Tiếp theo bạn cần CREATE EXTERNAL TABLE 

  - để liên kết bảng với dữ liệu trong S3 của bạn vì vậy nên tìm lại đường dẫn của urc s3 của bạn ở
  
    - **Billing and Cost Management ->Data Exports->cost-report-daily**
  - Tìm và sao chép link như hình sau:
  - ![VPC](/images/3.connect/3.7.png)
5. Sửa lại đoạn code theo đường dẫn của bạn:

  CREATE EXTERNAL TABLE IF NOT EXISTS cost_usage_db.cur_cost_data (

 identity_line_item_id string,

 bill_bill_type string,

  bill_billing_entity string,

  bill_invoice_id string,

  bill_payer_account_id string,

  bill_billing_period_start_date string,

  bill_billing_period_end_date string,

  line_item_usage_account_id string,

  line_item_line_item_type string,

  line_item_usage_start_date string,

  line_item_usage_end_date string,

  line_item_product_code string,

  line_item_usage_type string,

  line_item_operation string,

  line_item_availability_zone string,

  line_item_resource_id string,

  line_item_usage_amount double,

  line_item_unblended_rate double,

  line_item_unblended_cost double,

  line_item_currency_code string,

  product_product_name string,

  pricing_term string,

  pricing_unit string

)

PARTITIONED BY (year string, month string)

STORED AS PARQUET

LOCATION **'s3://aws-cost-usage-data-trieu/cur-data/'**

TBLPROPERTIES (

  "projection.enabled" = "true",
  "projection.year.type" = "integer",
  "projection.year.range" = "2024,2026",
  "projection.month.type" = "integer",
  "projection.month.range" = "1,12",
  "storage.location.template" = "s3://aws-cost-usage-data-trieu/cur-data/${year}/${month}/"

);

![VPC](/images/3.connect/3.8.png)


6. Clear và chạy câu lệnh trên 
  
- tiếp tục chạy :``` MSCK REPAIR TABLE cost_usage_db.cur_cost_data;```
![VPC](/images/3.connect/3.9.png)

- Vì tài khoản của tôi chưa có phát sinh chi phí trong tháng đó nên sẽ không có gì 