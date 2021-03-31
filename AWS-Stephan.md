* AWS -> Regions(Around the world) -> Availability Zones(Physical Datacenters) 
* IAM -> Identity and Access Management :
* * Don't use Root account apart for initial set up
* * User represents physical person, Groups represents group of people, Role represents to machine.
* * Policies - Defines (user,Group or role) do and can't do, permissions are governed by JSON.
* EC2 - Elastic Cloud Computing, it consists of below
* * Renting Virtual Machines
* * Storing data in virtual machines(EBS) - EBS - Elastic Block Store
* * Distributing load across machines (ELB) - Elastic load balancer 
* * scaling groups based on Auto scaling groups(ASG)
* * Security Group - Firewall for your instance
* * We can connect to EC2 via SSH/Putty/EC2 Instance Connect(Browser) - ssh -i *.pem ec2-user@ipv4 address
* Security Groups - fundamental for network security for AWS
* * ALLOW, INBOUUND - Outside world to EC2 Instance machine, OUTBUND - EC2 Instance Machine to outside machine
* * Security groups restricted only to particular region, if it is different region then new security group needs to be created. 
* * IPV4 - used for communicating between the machines(0-255.0-255.0-255.0-255) and IPV6 - used for IOT
* * Public IPV4 - Must be unique across the whole web
* * Private IPV4 - Available in private Network and connect to internet via gateway
* * Public IPV4 will change once we restart the Instance, to keep static then ELastic IPV4
* * Not recommented to use ELastic IPv4
* * * They often reflect poor architecture decisions
* * * Instead use a random public IP and register DNS name to it.
* * * Instean use loadbalancer and don't use a public IP.
* EC2 User Data - BootStrap our Instances by using Ec2 User Data script - Bootstrap - Start of the server Instance and run only once during startup 
* EC2 Instance Types 
* * OnDemand Instances - short workload and predictable pricing - Pay on the go
* * Reservered - (Minimum 1 year) - Traditional IT - Discount upto 75% compared to OnDemand
* * * Reserved Instances : Long workloads 
* * * Convertible Reserved Instances : long workload with flexible instances 
* * * Scheduled Reserved Instances : examples - every thursday between 3PM and 6PM
* * Spot Instances - short workloads,for cheap - Discount upto 90% compared to OnDemand
* * Dedicated Instances - No other customer share the Instances
* * Dedicated Hosts - Book entire physical server

* Elastic Load Balancer - Distribute the traffic to the EC2 Instances 
* Three types of ELB : 
* * Classic Load Balaner : (v1 - old generation) - 2009 - HTTP,HTTPS, TCP
* * Application Load Balancer : (v2 - New generation) - 2016 - HTTP,HTTPS, Web Sockets 
* * Network Load Balancer :  (v3 - New generation) - 2017 - TCP, TLS, UDP
* AWS EBS : Elastic Block Storage 
* * EC2 Instance can killed unexpectedly, so we need to attach the volume called as EBS 
* * Its Network Drive not physical drive and uses network to communicate and easily can be detached from EC2 Instance
* * Attached to availability zone cant use in another zone
* * EBS Volume 4 types :
* * * GP2(SSD)
* * * IOI(SSD)
* * * STI(HDD)
* * * SCI(HDD)
* AWS EFS : Elastic File storage 
* * Available in multiple zones and very costly compared to EBS.
* AWS RDS : Relational Database services
* * Managed db service for db use SQL as a query language
* * Allows to create db in cloud and managed by aws
* * Postgresql,Mysql,oracle,mariadb,microsoft sql server and aurora(AWS owned)




