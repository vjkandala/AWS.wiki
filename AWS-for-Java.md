https://www.youtube.com/watch?v=Ok1xlcQArzs&list=PLLeJtf87cXRvWqf1Wn2WLndyqtQ5BSHec&index=1

AWS IAM

- Need to create user - user,groups,policies 

- Download pem file which has user,password,access key Id,secret access Id and url to access

AWS CLI 

- Basically cant provide console access to all so need to access via CLI 

- aws version

- aws configure 

  asks for access key and secret access Id
  
  default region name - us-east-2 
  
  default output format - json
  
- aws s3 ls 

- aws s3 mb s3://<bucket-name> - make bucket

- aws s3 cp <filename> s3://<bucket-name> - copy from local to aws s3

AWS SDK - connects to AWS cloud or account 

- will use eclipse or sts and AWS SDK in pom

- Add Dependency and Dependency Management need to add in the eclipse pom

- AmazonS3 s3=AmazonS3ClientBuilder.standard.build();

- s3.listBuckets() - returns list of bucket

- No Need to set up anything, once CLI is done eclipse will pick it up otherway we can set up using BasicAWSCredentail

-  AmazonS3 s3=AmazonS3ClientBuilder.standard.build().withCredentials(basicAWSCredentails);

AWS EC2

- PuttyGen and Putty and WCP connect to EC2 via upload

AWS Lambda 

- Serverless 

class Trigger extends RequestHandler<S3Event, String>

