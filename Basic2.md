AWS - https://www.youtube.com/watch?v=MmsoIcYrXJU

Compute : 

EC2 - Elastic Cloud compute - Its like server - its Infratracture as service

Elastic Beanstalk - Advance version of EC2 - Web application server - Platform as service - Only Web Application not backend

Diff between EC2 and Elastic Beanstalk 

EC2 - Need to understand the Infrasture unlike in Elastic Beanstalk not required

EB we can upload the war via dashboard

AWS Lamdba -  Advanced version of EC2 ,

Cant host the application, cant upload the war

Mainly used for backend processing

Does Data Procesing and respond to the server  

Execute the Backend code without interption

Autoscaling

Based on threshold - collective CPU > 80% autoscaling is triggered

Always need to work with load balancer 

AWS LoadBalancer 

Common IP address but load balancer will redirect to available instance 
Constantly keep check on all the instances ruuning and if there is failure it will re route the request to other instance.
If unhealthy loadbalancer will not send request to the server or instance 

AWS ECR - Elastic Container Registtry :Docker Registry - easy to deploy Docker Images

Containter 

AWS ECS - Elastic containter Services

- Run Docker Images 

Storage :

Amazon S3 - Simple Storage Service- Object Storage Service that offers industry leading scalability,data scalability, securoty and Performance

- What ever is stored in s3 acts like Object

- Holds static files and host static websites 

- Bucket is not but the root older 

Amazon Glacier 

- secure, durable and extremely low cost cloud storage services for data archiving and long term backup
- takes s3 back and takes 2-3 hr to retrieve an object 

Amazon Elastic File System

- simple, scalable , elastic file system for linux based workloads for use with AWS cloud Services and on-premises resources 

Aws Storage Gateway

- Connects to onpremise gateway to aws gateway 

Database : 

Amazon RDS 

- Relation database service under this we can connect oracle, MYSQL , postgre etc 

- Manages the database 

- Not database, but manages database 

Dynamo DB

- Its like NoSQL Database store unstructured data.

Amazon Redshift 

- Connects to multiple database 

ElastiCache 

- cache between user and backend

Security :  

IAM - Identity and Access Management - enables you to manage access to AWS services and resources securly 

- We can create multiple users and restict access to particular resource

AWS KMS

Management : 

AWS CloudFormation

OpsWorks 

CloudTrail 

Cloudwatch

Application Integration : 

Simple Notification Services 

- Sends notification to other aws services 

- Works on Publisher and Subscribers 

Simple Queue Service

- fully managed message queue service that enables you to decouple and scale microservices,distributed systems and serverless applicaion


