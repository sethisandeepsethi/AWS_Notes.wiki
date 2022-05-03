# AWS Migration and Transfer Services
## AWS Migration Hub
Transfer happens via VPN  or AWS Direct Connect

Collectively migration tools are called AWS Migration Hub. It consists of following:
* **AWS Server Migration Service** - from local servers (where AWS SMS Connector is installed ) to AMI. Then this AMI is used to create EC2 instances
* **AWS Database Migration Service** - from local DB (or Other DB hosted in EC2, RDS etc) to Amazon RDS / RedShift / Aurora / DynamoDB / Document DB etc
* **AWS DataSync** - from NAS / File server (where DataSync software agent is installed) to Amazon S3 or EFS or Amazon FSx for Windows

## AWS Snowball Family
* AWS Snowball ( 50 - 80 TB - petabyte scale) and Snowmobile (100 PB - exabyte scale) migrate large volume of data to AWS
* Snowcone small device
* Snowball Client needs to be installed in local computer












