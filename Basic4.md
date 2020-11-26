https://www.youtube.com/watch?v=3yYikejMqXE&list=PL4x1EcudG2hsccoqsbJPn9R0_6ax2toG9&index=1

Amazon web services : came into existence in 2006 - https://www.youtube.com/watch?v=rQv2zFuRHCs&list=PL4x1EcudG2hsccoqsbJPn9R0_6ax2toG9&index=2
Initialy released EC2, IAM and S3, now more than 150+services 

VPC - Virtual Private cloud

- Every company has VPC
- IP Address
  - Private - Within your company - static IP - DHCP provider 
  - Public - Global Access - Dynamic IP - ISP providers - Need to pay
  - Elastic IP - static public IP - fixed to account and region specific 

Regions - Availability Zones (Datacenters)

VPC - Regions 
Subnet - Zones 

Every region has max 5 vpc 

VPC Imp Concepts 

IGW :

- Internet Gateway - Traffic is pass through this - Global Access - 1 VPC - 1 IGW

Public Subnet :  collection of servers 

- IGW is attached to public subnet always not private subnet  
- Public IP is must and should under the public subnet 

Private Subnet : 

- only private IP 

Route Table : 

- Routing 

 - Custom Route Table for Public subnet 
 - Main Route Table for Private subnet 
 
NAT : network access translator 

- Permission -should be under public subnet  

- NAT Gateway 	- our company need to handle 

- NAT Instance - Amazon handles it 

NACL : Network access control list 

- gateway for public and private subnet

Security Group or Firewall 

- Each Server in the Public and Private subnet has security group or acts like lock

EC2 : 

two types of servers : 

- Elastic Compute cloud EC2 - Servers 
- EBS - Elastic block storage 

EC2 - 

Payment Servers 

Ondemand - hourly basis - Life time 
Reserved - long term - 1 or 3 yr 
spot instances - Life Duration - 6hr

EBS - Elastic block storage 

Server level Storage - Hard disk drive  -- handled by us - ex EBS 
Serverless Storage  - google drive/ drop box - maintained by google - ex : S3/Glacier 
File level Storage - Oraganization - NFS - EX : AWS EFS

REplication 

Volume types : 

Feneral Purpose SSD(Solid state Drive) - Low latency 

Provisional IOPS(Input output per second)

Magnetic - very slow 

Backups : 

Server level backup - AMI -amazon machine Image 

volume Level Backup - Snapshot

Instance Types : 

Tags: