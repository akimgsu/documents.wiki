## Serverless Architecture
### DeCoupling
* Tight Coupling
* Lose Coupling
#### SQS
* 256 kb, stored 14 days
#### SNS
* Pub/Sub messaging service
* Support multi protocols: Email, http(s), sqs, sms, Lambda
* Fan Out Architecture
### Event
* Event(Traffic light) vs Order(Traffic police)
#### AWS EventBridge
* Serverless Event bus
* AWS API Call via ColoudTrail
* Amazon CloudWatch
```
1. Create a bucket for image resize
2. Create a role for full access s3 and full access Cloudwatch
3. Create a lambda for image resize(upload zip file in demo-lambda-image-resize)
4. Add event notification to the bucket 
```
### Serverless Framework
* Open source framework for Serverless Architecture
* Deploying & managing AWS Lambda
* Creating AWS infra by CloudFormation base
* Serverless.yml 
* Serverless CLI : --config or -c, function of -f, --aws-profile ex: serverless deploy --aws-profile cloud_user -f jwt_decode_get

### EventBridge
* API Gateway, CloudWatch, SQS, SNS...
* Modes: pattern and cron
* Pattern will be in array 
```
{
"detail-type": ["EC2 Instance State-change Notification"],
"source": ["aws.ec2"],
"detail": {
"state":["running"]
}
}
```
* InputTransformer (Event formmater)
```
"'<InstanceID>' is changed to '<State>'."
InstanceID: "$.detail.instance-id"
State: "$.detail.state"
```  

## Serverless
* Data Center -> IaaS/PaaS -> Container -> Serverless
* No provision, OnDmand, High Availability, False-Tolerance
* Event driven, Parallel computing
### Lambda
#### Deployment Package
* zip: 50mb, unzip: 250mb, editor: 3mb
* Using S3, Contianer, Lambda Layer
* General Configuration: IAM, 128mb~10GB, 15minutes
* /tmp storage: 512mb ~ 10gb
* Trigger: API gateway, SQS, S3, Event
* Others: Permissions, tag, Environment Variables
* Test Event: template, private, sharing

### API Gateway
* Support HTTP/Websocket protocols
* Managing security with API Key (limit calling api)
* Deploy (Canary)

### JSON Web Token
* RFC 7519 standard, JSON token based on Claim
* Claim: Token has informations and need to set expire time
* Claim cons: Impossible cancel the token, Token security(use ssl or secured channel)
#### Structure
* Header: type & algorithm 
* Payload: iss(Issuer), sub(Subject), exp(Expiration), iat(IssuedAt)
* Signature: encapsulated string(secretkey)
```
Create key: openssl rand -base64 172 | tr -d '\n' 
```








