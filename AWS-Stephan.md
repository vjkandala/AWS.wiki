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
* * Public IPV4 - 
