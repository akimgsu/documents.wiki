# Network
## Private IP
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

# DevOps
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
```
start an instance
sudo -s
yum install httpd -y
service start httpd 
```

### Systems Manager Session Manager
* 완전 관리형 AWS Service, able to manage EC2, On Promise instance, Virtual Machine with shell or CLI

### AWS SSO
