This section will cover how to create CloudFormation templates conforming to the AWS Serverless
Application Model and how to validate said template.

### CloudFormation Overview

[AWS CloudFormation](https://aws.amazon.com/cloudformation/) is a service that allows you to
describe your infrastructure model in a text file and deploys it in any region and account.
The file serves as the source of truth for your entire environment.

The AWS Serverless Application Model leverages CloudFormation for you to describe your
serverless architecture in simple and clear syntax. With it, you are able to deploy your
functions, APIs and database tables without having to access the AWS Management Console
at all.

### AWS SAM prerequisites

In order to deploy your serverless app, we need:

* [AWS CLI](https://aws.amazon.com/cli/) installed and configured
* A S3 bucket to store the packaged code for deployment

> To execute commands against your AWS account, you need to configure a user for the AWS CLI
to act on your behalf. In the IAM management console, create a user with *programmatic access*,
add the necessary permissions to it, then run `aws configure` to include said credentials to
run CLI commands as.

Once you have the CLI up and running, run the following command to create the bucket:

```bash
aws s3api create-bucket --bucket <bucket-name>
```

### Creating the SAM template

In a SAM template, you must declare at least three things: the template format version,
which is currently `2010-09-09`; the `Transform` line that indicates that this is a SAM
template as opposed to a regular CloudFormation template; and at least one resource.

```bash
nano template.yml
```

```yaml
AWSTemplateFormatVersion: 2010-09-09
Transform: AWS::Serverless-2016-10-31

Resources:
```

#### Declaring the resources

The SAM template must declare the following resources:

* Three Lambda functions: the `getPosts` function, the `newPost` function and the
  `convertToAudio` function
* A SNS topic that will trigger `convertToAudio` whenever `newPost` publishes a new ID to it
* A S3 bucket to store the audio files Polly will generate
* A S3 bucket that will serve as the front-end
* A DynamoDB table that will store the posts
* An IAM execution role for the Lambda functions

##### Lambda functions

The Lambda functions are represented by the `AWS::Serverless::Function` resource type on SAM.

```bash
nano template.yml
```

```yaml
# ...

Resources:
  GetPosts:
    Type: AWS::Serverless::Function
    Properties:
      Handler: index.handler
      CodeUri: ./functions/getPosts
      Runtime: nodejs8.10
      ExecutionRole: !GetAtt ExecutionRole.Arn
      Environment:
        Variables:
          DYNAMODB_TABLE: Posts
      Events:
        GetAllPosts:
          Type: Api
          Properties:
            Method: get
            Path: /posts
        GetPostById:
          Type: Api
          Properties:
            Method: get
            Path: /posts/{id}
```

In the example above, we have declared the Lambda function to get the posts. Notice that this
template also serves as documentation for your infrastructure. We have declared the runtime
for our function, where the code is stored, which role it will assume, the environment variables
and the events that will trigger its execution. When we declare API calls as triggers, SAM
translates that to a new API that should be created with all the paths declared in the template.

> CloudFormation provides certain functions called *intrinsic functions* that it interprets
when you deploy the template. For more information on said functions, access the
[documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference.html).

The other functions should be declared similarly to this one.

```yaml
Resources:
  GetPosts:
  #...
  NewPost:
    Type: AWS::Serverless::Function
    Properties:
      Handler: index.handler
      CodeUri: ./functions/newPost
      Runtime: nodejs8.10
      ExecutionRole: !GetAtt ExecutionRole.Arn
      Environment:
        Variables:
          DYNAMODB_TABLE: Posts
          SNS_TOPIC: !Ref SnsTopic
      Events:
        CreatePost:
          Type: Api
          Properties:
            Method: post
            Path: /posts
  ConvertToAudio:
    Type: AWS::Serverless::Function
    Properties:
      Handler: index.handler
      CodeUri: ./functions/getPosts
      Runtime: nodejs8.10
      ExecutionRole: !GetAtt ExecutionRole.Arn
      Environment:
        Variables:
          DYNAMODB_TABLE: Posts
          BUCKET_NAME: !Ref AudioBucket
      Events:
        Trigger:
          Type: Sns
          Properties:
            Topic: !Ref SnsTopic
```

##### Execution role

IAM roles are represented by the `AWS::IAM::Role` resource type and must also be included
under the `Resources` section. The policies will be declared inline and are the same as the
ones described under the First Steps function step.

```yaml
Resources:
  # ...
  ExecutionRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: 2012-10-17
        Statement:
          - Effect: Allow
            Principal:
              Service:
                - lambda.amazonaws.com
            Action:
              - sts:AssumeRole
      Policies:
        - PolicyName: TTSPolicy
          PolicyDocument:
            Version: 2012-10-17
            Statement:
              - Effect: Allow
                Action:
                  - polly:SynthesizeSpeech
                  - dynamodb:Query
                  - dynamodb:Scan
                  - dynamodb:PutItem
                  - dynamodb:UpdateItem
                  - sns:Publish
                  - s3:PutObject
                  - s3:PutObjectAcl
                  - s3:GetBucketLocation
                  - logs:CreateLogGroup
                  - logs:CreateLogStream
                  - logs:PutLogEvents
                Resource: "*"
```

This is the same role that the functions are referencing on their declarations. Resources are
referenced on the template by their *logical names*, the keys that we assign when declaring
the resource.

##### SNS Topic

SNS topics are represented by the `AWS::SNS::Topic` resource type. We won't need to add further
configuration to it, since it will be just an event bus, so we can only say that we will have
a topic and go on.

```yaml
Resources:
  # ...
  SnsTopic:
    Type: AWS::SNS::Topic
```

##### S3 Buckets

We need two buckets: the one that will store the audio files generated by Polly and the one
that will host the front-end. Buckets are represented by the `AWS::S3::Bucket` type.

```yaml
Resources:
  # ...
  AudioBucket:
    Type: AWS::S3::Bucket
    Properties:
      AccessControl: PublicRead
  WebsiteBucket:
      Type: AWS::S3::Bucket
      Properties:
        AccessControl: PublicRead
        WebsiteConfiguration:
          ErrorDocument: index.html
          IndexDocument: index.html
```

##### DynamoDB Table

In SAM, tables are represented by the `AWS::Serverless::SimpleTable` resource type. If you
need more sophisticated features, use the `AWS::DynamoDB::Table` resource type instead.

```yaml
Resources:
  # ...
  Posts:
    Type: AWS::Serverless::SimpleTable
    Properties:
      TableName: Posts
```

> By default, 5 read capacity and 5 write capacity units are provisioned and we only need to
declare it in the template unless this provisioned throughput is not enough.

#### Outputs

In practice, if we were to deploy this template, we would have been able to. But we need
some information from CloudFormation once this stack is deployed: namely the base URL for
the API that SAM generated and the website URL for the `WebsiteBucket`. For that purpose,
there is also a section called `Outputs`, where CloudFormation will display the information
thereby declared in the Outputs tab.

```yaml
Outputs:
  ApiEndpoint:
    Value: !Sub https://${ServerlessRestApi}.execute-api.${AWS::Region}.amazonaws.com/Prod
    Description: AWS API Gateway endpoint
  WebsiteUrl:
    Value: !GetAtt WebsiteBucket.WebsiteURL
    Description: URL to access the app's front-end
```

### Wrap-up

The SAM template looks like this so far:

```yaml
AWSTemplateFormatVersion: 2010-09-09
Transform: AWS::Serverless-2016-10-31

Resources:
  GetPosts:
    Type: AWS::Serverless::Function
    Properties:
      Handler: index.handler
      CodeUri: ./functions/getPosts
      Runtime: nodejs8.10
      Role: !GetAtt ExecutionRole.Arn
      Environment:
        Variables:
          DYNAMODB_TABLE: Posts
      Events:
        GetAllPosts:
          Type: Api
          Properties:
            Method: get
            Path: /posts
        GetPostById:
          Type: Api
          Properties:
            Method: get
            Path: /posts/{id}
  NewPost:
    Type: AWS::Serverless::Function
    Properties:
      Handler: index.handler
      CodeUri: ./functions/newPost
      Runtime: nodejs8.10
      Role: !GetAtt ExecutionRole.Arn
      Environment:
        Variables:
          DYNAMODB_TABLE: Posts
          SNS_TOPIC: !Ref SnsTopic
      Events:
        CreatePost:
          Type: Api
          Properties:
            Method: post
            Path: /posts
  ConvertToAudio:
    Type: AWS::Serverless::Function
    Properties:
      Handler: index.handler
      CodeUri: ./functions/getPosts
      Runtime: nodejs8.10
      Role: !GetAtt ExecutionRole.Arn
      Environment:
        Variables:
          DYNAMODB_TABLE: Posts
          BUCKET_NAME: !Ref AudioBucket
      Events:
        Trigger:
          Type: Sns
          Properties:
            Topic: !Ref SnsTopic
  ExecutionRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: 2012-10-17
        Statement:
          - Effect: Allow
            Principal:
              Service:
                - lambda.amazonaws.com
            Action:
              - sts:AssumeRole
      Policies:
        - PolicyName: TTSPolicy
          PolicyDocument:
            Version: 2012-10-17
            Statement:
              - Effect: Allow
                Action:
                  - polly:SynthesizeSpeech
                  - dynamodb:Query
                  - dynamodb:Scan
                  - dynamodb:PutItem
                  - dynamodb:UpdateItem
                  - sns:Publish
                  - s3:PutObject
                  - s3:PutObjectAcl
                  - s3:GetBucketLocation
                  - logs:CreateLogGroup
                  - logs:CreateLogStream
                  - logs:PutLogEvents
                Resource: "*"
  AudioBucket:
    Type: AWS::S3::Bucket
    Properties:
      AccessControl: PublicRead
  WebsiteBucket:
      Type: AWS::S3::Bucket
      Properties:
        AccessControl: PublicRead
        WebsiteConfiguration:
          ErrorDocument: index.html
          IndexDocument: index.html
  Posts:
    Type: AWS::Serverless::SimpleTable
    Properties:
      TableName: Posts
      
Outputs:
  ApiEndpoint:
    Value: !Sub https://${ServerlessRestApi}.execute-api.${AWS::Region}.amazonaws.com/Prod
    Description: AWS API Gateway endpoint
  WebsiteUrl:
    Value: !GetAtt WebsiteBucket.WebsiteURL
    Description: URL to access the app's front-end
```

**>> Next step**: [Run and Deploy SAM Template](/ultimagriever/serverless-text-to-speech/wiki/Run-and-Deploy-SAM-Template)
