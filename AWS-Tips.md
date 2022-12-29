## Session Manager
* Set SSM Agent
* Set AmazonEC2RoleforSSM managed policy
* VPC Endpoint: ssm, ssmmessages, ec2messages, logs
* open SG for 443 port
## HTTPS
### General
* buy HTTPS certification ($10)
* Set the install & certification in webserver
* Set environment for the webserver: applying https & http redirection ...
### AWS CloudFront
* AWS Certificate Manager(ACM) 
* AWS Route 53
### Application Load Balancer
## AWS Athena
* SQL query service for S3
* Create bucket, Upload logs, Create schema by AWS Glue Crawler
## 3 Tier Architecture
* Presentation tier, Application tier, Data tier
## AWS CloudWatch
### Basic metric
* Usage CPU
* Network input/output
* Disk read/write
* Others (T type instance credit...)
### Custom
* Memory, disk size ...
## S3
### signedURL
* aws s3 presign s3://akim92/resized/images/flower.jpg --expires-in 15
## EC2
### AWS EC2 Metadata
* 실행중인 EC2 instance의 메타데이터 IMDS(Instance Metadata Service)로 조회가능
* 169.254.169.254(IPv4), fd00:ec2::254(IPv6)
* v1: Request/Response
* v2: 인증토큰 발급(세션기반)
### Trusted Advisor
## AWS Service Catalog