
# DevOps
## AWS Security
### NACL
* Stateless firewall: need to control inbound & outbound both.
* A subnet has one NACL and A NACL has multi subnet.
* Can deny specific ip or port with "Rule#"
### Security Group(SG)
* Firewall service with NACL
* Allow port
* Instance 단위(exactly ENI)
* Statefull
* SG sources: IP Range(CIDR), Prefix list, Ref other Security group
### IAM - EC2
Authentication is the act of validating Authorization is a process of giving the user permission to access
* AWS Configure
* Role - temporary
### EventBridge
* EventBridge rule: Event Pattern & Schedule
* AWS API Call via CloudTrail - 미리 저정된 event 이외의 상황


 
## AWS Config
* Managing AWS resources: manage states & monitoring
* Region: Aggregator(Crossed region)
* Config rule: managing rule by aws and managing rule by custom(Guard:Policy-As-Code)
* Resource Inventory

## AWS Service Catalog
* AWS 자판기 서비스
* 관리자가 미릴 구성한 제품(AWS infras)과 제품을 사용할 수 있는 사용자를 지정

## AWS
### Console Access
* Root
* IAM
* Multi-Factor
### Program Access
* AWS CLI
* From IAM, Long-Term(Access key, secret key), Temporary Credential(Token)
### Temporary Credential
* 역할(Role)을 Identity가 Assume 해서 생성
* 동적생성
* Other Identity에게 자격 증명 부여가능(Google, Facebook, Open ID ....)
* Easy managing
* AWS STS
```
aws sts assume-role --role-arn arn:aws:iam::[AWS ACCOUNT]:role/assume-role-test --role-session-name mysession --profile [PROFILE]
```
### Permission Boundaries
* Infra protect
### EC2 Connection
| |ssh|EC2|Session Manager|EC2 Serial Console|
| -- | -- | -- | -- | -- |
| 인증방법 | key file | IAM | IAM | IAM/Password |
| Audit | n/a | Connection log only | connection log/ session log| Connection log only |
| Require | Internet | Internet Agent | Agent | root password |
| Perpose | ssh | ssh | ssh | Check booting and network issue |
| | Manage Key | | transfer file with SCP  | Password |


### Systems Manager Session Manager
* 완전 관리형 AWS Service, able to manage EC2, On Promise instance, Virtual Machine with shell or CLI

### AWS SSO

# Cloud
### Cloud Computing Model
* IaaS: Providing infra
* PaaS: Infra + OS + Runtime environments
* SaaS: Providing everythings
### Cloud Computing Deploy Model
* Public, Hybrid, Private
## Virtualization
* OS
* Privileged instruction: 시스템 요소들과 소통할수 있는 명령(OS만 가능)
* Bare-Metal(OS 가 하드웨어에 설치된 상태)
### History
* 1st: Fully Emulated
* 2nd: Paravirtualization: Hypervisor(가상화 매니져)
* 3rd: HVM(Hardware Virtual Machine) Guest-OS가 하드웨어와 통신, near bare-metal


## Basic Structure
* Region, AZ(Availability)
* Edge location(CDN)
### AWS Global Service
* CloudFront, IAM, Route53, WAF(Web Application Firewall)
#### Local Service
* Based on a region
* S3 looks like global but data itself belongs to a region
### ARN
### IAM
* User
* Group
* Policy: a documentation of what user, group & role can do
* Roll: 
* Credentials report of IAM
### EC2
#### Lifecycle
* Stop(Reboot changes public ip), EBS를 사용하는 인스턴스만 중지 가능, 최대 절전 모드(메모리 -> 하드드라이브)
* Reboot
```
start an instance
sudo -s
yum install httpd -y
service start httpd 
nano /var/www/html/index.html
```
### EBS
* Types: GP3, IO2, ST1(Throughput OLAP...), SC1(Cold HDD, Storing files), Standard(Backup)
* Snapshot: Usually storing on S3 and recover it from the S3
* EBS or Instance Storage
### Auto Scaling
* Vertical(Scale Up), Horizontal(Scale Out)
* Types: EC2, DynamoDB, Aurora, ECS ...
* Structure: EC2 type and size, AMI, SG, User data...
* CloudWatch and ELB
### Elastic Load Balancer
* Health Check
* Autoscaling & multi AZ
* 지속적으로 IP 주소가 바뀌며 IP 고정 불가능: 항상 도메인 기반으로 사용
* Types: Application, Network, Classic, GateWay
* Target Group: Instance, IP(private), Lambda, ALB
* Protocol: HTTP, HTTPS, gRPC ...
#### Application Load Balancer
* monitor traffic
#### Network Load Balancer
* Fast
* Elastic IP, TCP
#### Gateway Load Balancer
* Check traffic first
* 가상 어플라이언스 배포/확장 관리를 위한 서비스
### EFS
* Sharing storage, Comparing EBS
* Support Multi Connection, AZ(Mount Target)
* Read After Write
* Private Service
* Linux Only
* Types: General Purpose, Max IO
* Throughput mode: Bursting Throughput, Provisioned Throughput
* FSx for Windows File Server, SMB, Active Directory
* FSx for Lustre()
```
#cloud-config
package_upgrade: true
packages:
- nfs-utils
- httpd
runcmd:
- echo "$(curl -s http://169.254.169.254/latest/meta-data/placement/availability-zone).[fs-id].efs.us-east-1.amazonaws.com:/    /var/www/html/efs-mount-point   nfs4    defaults" >> /etc/fstab
- mkdir /var/www/html/efs-mount-point
- mount -a
- touch /var/www/html/efs-mount-point/test.html
- service httpd start
- chkconfig httpd on
- mkdir /var/www/html/efs-mount-point/sampledir
- chown ec2-user /var/www/html/efs-mount-point/sampledir
- chmod -R o+r /var/www/html/efs-mount-point/sampler
```
## Network
* Private IP
* IPv4 (4.3 billions)
### NAT(Network Address Translation)
* A method that able to communicate between private to public.
* Dynamic NAT: 공인 IP 그룹(NAT pool)에서 현재 사용 가능한 IP를 가져와서 연결
* Static NAT: 하나의 사설 IP를 고정된 하나의 공인 IP로 연결(AWS Internet Gataway)
* PAT(Port Address Translation) 많은 사설 IP를 하나의 공인 IP로 연결
### Classless Inter Domain Routing(CIDR)
* 여러 개의 사설망을 구축하기 위해 망을 나누는 방법
* CIDR Block: 192.168.2.0/24
* CIDR Notation
### VPC(Virtual Private Cloud) / Subnet
* Datacenter by region, 
* VPC elements: Subnet, Internet Gateway, NACL/Security Group, Route table, NAT Instace/NAT Gateway, Bastion Host, VPC Endpoint
#### Subnet
* A subnet must place in AZ
* Assign IP address in CIDR block range
* 10.0.0.0/24
* * 10.0.0.0: network address
* * 10.0.0.1: VPC Router
* * 10.0.0.2: DNS Server
* * 10.0.0.3: Future
* * 10.0.0.255: Broad Cast 
#### Route Table
* Traffic map

#### Internet Gateway

* IPv4(NAT), IPv4
#### NACL/ Security group
* ACL 1개 이상의 서브넷 내부와 외부의 트래픽을 제어하기 위한 방화벽 역할을 하는 VPC를 위한 선택적 보안 계층.
* A firewall like SG(security group)
* Subnet (SG is instance)
* SG를 먼저사용하고 그다음 ACL
* Stateless(즉 일반적으로 Outbound에  Ephemeral Port(임시포트) 범위를 영어 주어야 정상적 통신가능)
* NACL rules
* * 규칙번호: 규칙에 부여되는 고유 숫자이며 규칙이 평가되는 순서(낮은 번호 & 100 단위 씩 증가)
* * 트래픽유형(ssh=22, dns=53, udp=17 ..), 프로토콜(tcp, udp, smp ..)
* * 포트범위, 소스(IP address CIDR block)
#### NACL 고려할 점
* Stateless 방화벽이기 때문에, Outbound도 신경써야함.
* 임시포트 allow: linux(32768~61000) vista(49152-65535)
* 서브넷 내부의 트랙픽에 대해서는 적용되지 않음

#### SG(Security Group)
* Firewall Service 
* Port allow: Deny는 불가능(NACL로 해결)
* ENI단위, Stateful
##### Prefix List
* 하나 이상의 CIDR block 
##### 보안그룹 참조
* 보안 그룹안의 모든 instances 허용
* limit (2500), ENI(SG5 ~ 16)

* * NAT Instance/NAT GATEway
* Bastion Host
* VPC Endpoint
### ENI(Elastic Network Interface)
* Virtual Lan card in EC2: IP address & MAC address
* 실질적으로 의 EC2 서브넷 위치, 보안그룹 등 외부와 관련된 연결은 ENI 단위에서 결정 
* Multi ENI Architecture
* 보안그룹 적용은 ENI 단위 cf, NACL은 서브넷 단위
* Source/Destination Check: ENI는 기본적으로 자신이 발생시켰거나, 자신이 대상이 아닌 트랙픽 무시
* * NAT Instance등 자신을 위한 트랙필이 아닌 다르 대상에게 중계해주는 경우 해제 필요
* EC2 & Public IP
* * EC2 Public IP manages by Private IP table: EC2 stop and reboot, it changes Public IP

#### Elastic IP
#### Source Destination 

### NAT Gateway/ NAT Instance
* Private instance가 외부의 인터넷과 통신하기 위한 통로
* NAT Instance는 단일 EC2인스턴스, NAT gateway is AWS service
* Subnet 단위
### Bastion Host
* Private instance 에 접근하기 위한 EC2 instance
* Use session manager(Recommand)


