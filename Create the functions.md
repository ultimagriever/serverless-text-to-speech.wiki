This section will cover the cloud-side setup of the app. To start,
you will need to log in to the [AWS Management Console](https://console.aws.amazon.com).

### Structure

![Serverless Text-to-Speech app architecture](https://s3.amazonaws.com/serverless-tts-tutorial/Serverless+Text-to-Speech.png)

This app is going to need the following:
* Two S3 buckets:
  * A `website` bucket that will host our app's front-end
  * An `audio` bucket that will store the audio files
* A `ServerlessTTSPosts` DynamoDB table to store the entries
* Three Lambda functions:
  * A `getPosts` function that will retrieve the entries from DynamoDB
  * A `newPost` function that will create a new entry in DynamoDB
  * A `convertToAudio` function that will convert the text to speech and
  store the audio file in S3
* A `ServerlessTTSTopic` SNS topic that will trigger the `convertToAudio` function
* An API in API Gateway that will trigger the `getPosts` and `newPost`
functions.
* IAM roles to allow the Lambda functions to call the services
they need.

In this example, all resources are being created in the `us-east-1`
region.

### Create the Lambda IAM role

Access the IAM Management Console and create a new IAM role called
`ServerlessTTSRole` with the following policy:

```json
{
   "Version": "2012-10-17",
   "Statement": [
       {
           "Effect": "Allow",
           "Action": [
                "polly:SynthesizeSpeech",
                "dynamodb:Query",
                "dynamodb:Scan",
                "dynamodb:PutItem",
                "dynamodb:UpdateItem",
                "sns:Publish",
                "s3:PutObject",
                "s3:PutObjectAcl",
                "s3:GetBucketLocation",
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:PutLogEvents"
           ],
           "Resource": [
               "*"
           ]
       }
   ]
}
```

This will allow the Lambda functions to perform reads/writes to
the DynamoDB table, publish messages to the SNS topic, synthesize
speech with Polly, write to S3 and log to CloudWatch.

### Create the API Gateway environment

Create an API within API Gateway called `ServerlessTTSAPI`.
This API will be the trigger for the `getPosts` and `newPost` Lambda
functions. Deploy the API to a new `prod` stage and add logging
to CloudWatch Logs.

### Create the Lambda functions

After creating all the resources mentioned in the above list,
let's create the functions that will use these resources.

#### Create the `getPosts` function

In the [Lambda management console](https://console.aws.amazon.com/lambda/home?region=us-east-1),
create a new function called `getPosts` with the `ServerlessTTSRole`
role and Python 3.6 runtime. Add an API Gateway trigger to this
function with the `ServerlessTTSAPI` API. Set the deployment stage
to `prod` and security to "None". This means the endpoint will be
available to anyone in the internet.

This function will have the following code:

```python
# Lambda getPosts function
import boto3
import os
from boto3.dynamodb.conditions import Key, Attr

def lambda_handler(event, context):
    postId = event["postId"]

    dynamodb = boto3.resource("dynamodb")
    table = dynamodb.Table(os.environ["DB_TABLE_NAME"])

    if postId == "*" :
        items = table.scan()
    else :
        items = table.query(
            KeyConditionExpression = Key('id').eq(postId)
        )

    return items["Items"]
```

Under Environment Variables, set `DB_TABLE_NAME` to the DynamoDB
table name, `ServerlessTTSPosts`.

##### Setting up API Gateway

In the API Gateway Console, notice that Lambda has created a
new `getPosts` resource that takes any possible request. Delete
the `ANY` method and add a `GET` method that points to the
`getPosts` Lambda function instead.

Under Method Request, when visualizing the `GET` method on API
Gateway, add a `postId` query string parameter. We will need
this on the next step.

Under Integration Request, uncheck the "Use Lambda Proxy integration"
option: we're going to do this manually, since Lambda Proxy integration
sends the entire request to the `event` object passed to the function
and we only want the `postId` param. After that, add `postId`
to the URL Query String parameters mapped to `method.request.
querystring.postId` (the same we set up earlier). Then, under
Body Mapping Templates, create a new mapping template with
`application/json` as `Content-Type` and add the following
template:

```json
{
    "postId": "$input.params('postId')"
}
```

Now, you can test the API calls by returning to the Method
Execution screen and clicking on "Test". There, you will pass
`*` as the value for the `postId` query string param (since we
do not have any posts yet) and hit the "Test" button. You should
get an empty array as response. This call has just triggered your
`getPosts` Lambda function and you can check it under your CloudWatch
logs.

When you are done testing, deploy the API to the `prod` stage.

#### Create the `newPost` function

To create the `newPost` Lambda function, follow the same steps
you did to create the `getPosts` function, except we're going to
set up API Gateway a little bit differently from what we did last
time. Instead of setting `newPost` to `GET`, we'll set it to `POST`
and, this time, we don't need to set up any body mapping templates
because API Gateway will simply send the request body to Lambda.
We do need, however, to uncheck the Lambda proxy integration for
the request to work.

The code for the `newPost` function is as follows:

```python
import boto3
import os
import uuid

def lambda_handler(event, context) :
    recordId = str(uuid.uuid4())
    voice = event["voice"]
    text = event["text"]

    print('Generating new DynamoDB record with ID ' + recordId)
    print('Input Text: ' + text)
    print('Selected Voice: ' + voice)

    dynamodb = boto3.resource('dynamodb')
    table = dynamodb.Table(os.environ["DB_TABLE_NAME"])
    table.put_item(
        Item={
            'id': recordId,
            'text': text,
            'voice': voice,
            'status': 'PROCESSING'
        }
    )

    client = boto3.client('sns')
    client.publish(
        TopicArn = os.environ['SNS_TOPIC'],
        Message = recordId
    )

    return recordId
```

Notice that now we need to add a `SNS_TOPIC` env variable as well,
along with the `DB_TABLE_NAME`. The `SNS_TOPIC` variable is the
SNS topic ARN (Amazon Resource Name) of the topic we created earlier,
`ServerlessTTSTopic`. The ARN should be something like
`arn:aws:sns:us-east-1:<your account ID>:ServerlessTTSTopic`. Paste
that to the `SNS_TOPIC` variable and test it away with the following
payload:

```json
{
  "voice": "Joanna",
  "text": "Testing..."
}
```

> For more information on the available voices, check out the
Amazon Polly managemnet console.

#### Create the `convertToAudio` function

The `convertToAudio` function will trigger whenever the `ServerlessTTSTopic`
topic receives a message. It will take the DynamoDB item ID from
the message, use Polly to transform the text into speech and save
the MP3 file to the `audio` bucket. Then, it will update the DynamoDB
item to include the link to said file in the `audio` bucket.

Create the `convertToAudio` function the same way you did the
previous one, except it will take SNS triggers instead of API
Gateway triggers. Select the `ServerlessTTSTopic` topic from the
list of topics and click Save.

The code for the `convertToAudio` function is as follows:

```python
import boto3
import os
from contextlib import closing
from boto3.dynamodb.conditions import Key, Attr


def lambda_handler(event, context):

    postId = event["Records"][0]["Sns"]["Message"]

    print("Text to Speech function. Post ID in DynamoDB: " + postId)

    # Get post information from DynamoDB
    dynamodb = boto3.resource("dynamodb")
    table = dynamodb.Table(os.environ["DB_TABLE_NAME"])
    postItem = table.query(
        KeyConditionExpression=Key('id').eq(postId)
    )

    text = postItem["Items"][0]["text"]
    voice = postItem["Items"][0]["voice"]

    # Truncate text to pass to Polly synthesize_speech,
    # since it can only transform text with about 1500 characters.
    # We are going to divide the text into approximately 1000-character blocks
    # and then merge the audio files together.
    rest = text
    textBlocks = []
    while len(rest) > 1100:
        begin = 0
        end = rest.find(".", 1000)

        if end == -1:
            end = rest.find(" ", 1000)

        textBlock = rest[begin:end]
        rest = rest[end:]
        textBlocks.append(textBlock)
    textBlocks.append(rest)

    # For each block, invoke the Polly API to convert text to audio
    polly = boto3.client('polly')
    for textBlock in textBlocks:
        response = polly.synthesize_speech(
            OutputFormat='mp3',
            Text = textBlock,
            VoiceId = voice
        )

        # Save the audio stream to Lambda's temp directory. If there is more than one
        # text block, the audio stream will be merged into one file.
        if "AudioStream" in response:
            with closing(response["AudioStream"]) as stream:
                output = os.path.join("/tmp/", postId)
                with open(output, "ab") as file:
                    file.write(stream.read())


    # Save the audio file to S3
    s3 = boto3.client('s3')
    s3.upload_file("/tmp/" + postId, os.environ["BUCKET_NAME"], postId + ".mp3")
    s3.put_object_acl(
        Bucket=os.environ["BUCKET_NAME"],
        ACL="public-read",
        Key=postId + ".mp3"
    )

    location = s3.get_bucket_location(Bucket=os.environ["BUCKET_NAME"])
    region = location["LocationConstraint"]

    if region is None:
        url_beginning = "https://s3.amazonaws.com/"
    else:
        url_beginning = "https://s3-" + str(region) + ".amazonaws.com/"

    url = url_beginning \
        + str(os.environ["BUCKET_NAME"]) \
        + "/" \
        + str(postId) + ".mp3"

    # Update the item in DynamoDB
    response = table.update_item(
        Key={'id': postId},
        UpdateExpression="SET #statusAtt = :statusValue, #urlAtt = :urlValue",
        ExpressionAttributeValues={
            ":statusValue": "UPDATED",
            ":urlValue": url
        },
        ExpressionAttributeNames={
            "#statusAtt": "status",
            "#urlAtt": "url"
        }
    )
    
    return
```

To test whether this is working, try creating a new post. The
`newPost` function will send a message to the `ServerlessTTSTopic`
SNS topic, which will trigger the `convertToAudio` function,
which will find the DynamoDB item by the ID that's into the SNS
message, synthesize the text to speech with Polly, then upload
the MP3 file to the `audio` bucket.

### Section Summary

This section has covered:
* Setting up API Gateway
* Creating a DynamoDB table
* Creating a SNS topic
* Creating Lambda functions with Python 3.6
* Synthesizing text to speech with Amazon Polly

**>> Next step:** [Create the front-end](/ultimagriever/serverless-text-to-speech/wiki/Create-the-front-end)
