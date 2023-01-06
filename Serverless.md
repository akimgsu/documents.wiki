## Install & Start
* npm install -g serverless
* sls create --template aws-nodejs --path [sls/slsProject]
* sls deploy
## S3 Bucket
* Create Bucket
```
resources:
  Resources:
    DemoBucketUpload:
      Type: AWS::S3::Bucket
      Properties:
        BucketName: [BUCKET-NAME]
```
* Sync bucket and upload file(s) to the bucket
* npm install --save serverless-s3-sync
```
plugins:
  - serverless-s3-sync
custom:
  s3Sync:
    - bucketName: [BUCKET-NAME]
      localDir: UploadData
```
## API Gateway & Lambda
```
functions:
  getUser:
    handler: src/lambdas/getUser.handler
    events:
      - http:
          path: get-user/{ID}
          method: GET
          cors: true
```
## Webpack
* npm i --save serverless-webpack webpack
* sls -f getUser(in functions)
```
plugins:
  - serverless-webpack
package:
  individually: true
```
## Dynamo DB
* add TableName to the custom section.
```
resources:
  Resources:
    MyDynamoDbTable:
      Type: AWS::DynamoDB::Table
      Properties:
        TableName: ${self:custom.tableName}
        AttributeDefinitions:
          - AttributeName: ID
            AttributeType: S
        KeySchema:
          - AttributeName: ID
            KeyType: HASH
        BillingMode: PAY_PER_REQUEST
```
## Environment & IAM
```
provider:
  environment:
    tableName: ${self:custom.tableName}
  iamRoleStatements:
    - Effect: Allow
      Action:
        - dynamodb:*
      Resource: "*"
```
## Securing API Gateway with API keys
* Check docs: https://www.serverless.com/framework/docs/guides/upgrading-v3
```
provider:
  apiGateway:
    apiKeys:
      - free:
        - freeApiKey
      - paid:
        - paidApiKey
    usagePlan:
      - free:
          quota:
            limit: 20
            period: MONTH
          throttle:
            rateLimit: 5
            burstLimit: 20
      - paid:
          throttle:
            rateLimit: 100
            burstLimit: 200
```
```
functions:
  getUser:
    handler: src/lambdas/getUser.handler
    events:
      - http:
          path: get-user/{ID}
          method: GET
          cors: true
          private: true
```
## Proxy 
* Case: using old services
```
functions:
  proxy:
    handler: src/lambdas/proxy.handler
    events:
      - http:
          path: chuck-norris/{proxy+}
          method: ANY
          integration: http-proxy
          request:
            uri: http://api.icndb.com/{proxy}
            parameters:
              paths:
                proxy: true
```
## IAM assumeRole
```
    AssumeRole:
      Type: AWS::IAM::Role
      Properties:
        RoleName: testAssumeRole
        AssumeRolePolicyDocument:
          Version: "2012-10-17"
          Statement:
            - Effect: Allow
              Principal:
                Service:
                  - lambda.amazonaws.com
                  - apigateway.amazonaws.com
              Action:
                - sts:AssumeRole
```
## Web socket
```
functions:
  websocket-connect:
    handler: src/lambdas/websockets/connect.handler
    events:
      - websocket:
          route: $connect
```
## Lambda hook
* npm i --save lambda-hooks
* https://www.npmjs.com/package/lambda-hooks
```
const { useHooks, logEvent, parseEvent, handleUnexpectedError } = require('lambda-hooks');
const withHooks = useHooks({
    before: [logEvent, parseEvent],
    after: [],
    onError: [handleUnexpectedError],
});
module.exports = {
    withHooks,
};
```