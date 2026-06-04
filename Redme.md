# Data Ingestion from S3 to RDS with Fallback to AWS Glue using Dockerized Python Application

## *Introduction*

### This project demonstrates how to build an end-to-end data ingestion pipeline on AWS using a Dockerized Python application.  
The application reads CSV data from Amazon S3, processes it using Pandas, and inserts it into an Amazon RDS (MySQL) database.  
If the RDS database is unavailable, the application automatically falls back to AWS Glue Data Catalog.

This project showcases practical usage of AWS services, IAM roles, Docker, and Python for real-world data engineering use cases.

Services Used:
* 1. Amazon S3
* 2. Amazon RDS (MySQL)
* 3. AWS Glue
* 4. Amazon EC2
* 5. Docker

![](./img/Dia.png)

---

## Step 1 : Launch EC2 Instance

* Go to AWS Console → EC2.
* Click **Launch Instance**.
* Choose **Ubuntu 22.04 AMI**.
* Select instance type (t2.micro).
* Configure security group:
  * Allow SSH (22)
  * Allow MySQL (3306)
* Attach IAM Role with:
  * AmazonS3ReadOnlyAccess
  * AmazonRDSFullAccess
  * AWSGlueConsoleFullAccess
* Launch the instance.


![](./img/instance.png)
---

## Step 2 : Create S3 Bucket and Upload CSV

* Navigate to **Amazon S3**.
* Create a new bucket.
* Upload the CSV file (`employees.csv`) into the bucket.


![](./img/s3.png)

![](./img/uploadfile.png)
---

## Step 3 : Create RDS MySQL Database

* Navigate to **Amazon RDS**.
* Click **Create Database**.
* Engine: MySQL
* DB Name: employees
* Username: admin
* Port: 3306
* Enable public access.
* Allow EC2 security group.


![](./img/RDS.png)

![](./img/emp.png)
---

## Step 4 : Security Best Practices

* IAM Role used instead of AWS access keys.
* No hardcoded credentials.
* Environment variables used for secrets.

![](./img/IAM.png)
---


## Step 5 : Create Python Application

### * main.py : Reads data from S3 and inserts into RDS with Glue fallback.

---

## Step 6 : Create requirements.txt
```
boto3
pandas
sqlalchemy
pymysql
s3fs
```
---

## Step 7 : Create Dockerfile
```
FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ .

CMD ["python", "main.py"]

```

---

## Step 8 : Build Docker Image
```
docker build -t s3-rds-glue-app .
```

---

## Step 9 : Run Docker Container
```
docker run --rm \
--network host \
-e AWS_EC2_METADATA_DISABLED=false \
-e AWS_REGION=us-east-1 \
-e S3_BUCKET=sayali-s3-rds-glue-bucket \
-e S3_KEY=employees.csv \
-e RDS_HOST=employee-db.cct4ueuoqoa4.us-east-1.rds.amazonaws.com \
-e RDS_USER=admin \
-e RDS_PASSWORD=Admin_1234 \
-e RDS_DB=employees \
-e RDS_TABLE=employees \
-e GLUE_DATABASE=employees_glue \
-e GLUE_TABLE=employees_table \
s3-rds-glue-app
```

![](./img/files.png)
---

## Step 10 : Output Verification

* Verify data inserted into **RDS MySQL table**.
* Verify **Glue Database and Table** created.
* Check Docker container logs.

![](./img/Final.png)


![](./img/databasecopy.png)

---

## Conclusion

This project successfully demonstrates a scalable and secure AWS data ingestion pipeline using Docker and Python.  
It highlights real-world cloud practices such as IAM role-based access, fault tolerance using AWS Glue fallback, and containerized deployments.

---