This section is similar to the one in the [First Steps block](/ultimagriever/serverless-text-to-speech/wiki/Create-the-functions),
except we are going to write in Node.js and we need to follow the Lambda API Gateway proxy
instead of writing our own mappings.

Create a folder in your machine, then open the terminal in that folder. That folder will be
hereby referred to as **project root**. Inside the project root, we will create a `functions`
folder, where our functions' codes will reside, similarly to how the code is organized in this
repo.

```bash
mkdir functions
```

### Create the `getPosts` function

The `getPosts` function will retrieve all posts from DynamoDB or a single post if provided an ID.

```bash
mkdir functions/getPosts
nano functions/getPosts/index.js
```

```javascript
const AWS = require('aws-sdk');

exports.handler = async (event, context) => {
  const dynamodb = new AWS.DynamoDB({ endpoint: process.env.DYNAMODB_ENDPOINT });

  if (event.pathParameters) {
    const params = {
      TableName: process.env.DYNAMODB_TABLE,
      KeyConditionExpression: "id = :id",
      ExpressionAttributeValues: {
        ":id": {
          S: event.pathParameters.id
        }
      }
    };

    const result = await dynamodb.query(params).promise();

    return {
      statusCode: 200,
      body: JSON.stringify(result["Items"]),
      headers: {
        'Content-Type': 'application/json'
      }
    };
  }

  const result = await dynamodb.scan({ TableName: process.env.DYNAMODB_TABLE }).promise();

  return {
    statusCode: 200,
    body: JSON.stringify(result["Items"]),
    headers: {
      'Content-Type': 'application/json'
    }
  }
};
```

> In this example, we are already assuming that there is a DynamoDB table, and also that
the function will trigger to two distinct API Gateway paths: `/posts` and `/posts/{id}`.
Since it is using Lambda API Gateway proxy, you can get any information related to the request
from the `event` object, such as path params, query string params, headers and the like.

### Create the `newPost` function

The `newPost` function will create a new post, publish a message to a SNS topic containing
the newly created post's ID, then respond with said ID.

```bash
mkdir functions/newPost
nano functions/newPost/index.js
```

```javascript
const AWS = require('aws-sdk');
const uuid = require('uuid');

exports.handler = async (event, context) => {
  const id = uuid.v4();
  const body = JSON.parse(event.body);
  const { voice, text } = body;

  console.log(`Generating new DynamoDB record with ID ${id}`);
  console.log(`Input text: ${text}`);
  console.log(`Selected Voice: ${voice}`);

  const dynamodb = new AWS.DynamoDB({ endpoint: process.env.DYNAMODB_ENDPOINT });

  const params = {
    TableName: process.env.DYNAMODB_TABLE,
    Item: {
      id: {
        S: id
      },
      text: {
        S: text
      },
      voice: {
        S: voice
      },
      status: {
        S: 'PROCESSING'
      }
    }
  };

  try {
    await dynamodb.putItem(params).promise();
  } catch (e) {
    return {
      statusCode: 500,
      body: JSON.stringify({
        message: 'Could not insert to database'
      })
    };
  }

  const sns = new AWS.SNS();

  const microtime = (new Date()).getTime();
  console.log(`Publishing message ${id} to Topic ${process.env.SNS_TOPIC}...`)
  await sns.publish({
    Message: id,
    TopicArn: process.env.SNS_TOPIC
  }).promise();

  console.log(`Published ${id} to ${process.env.SNS_TOPIC} within ${((new Date()).getTime() - microtime)} milliseconds.`);

  return {
    statusCode: 201,
    body: id,
    headers: {
      'Content-Type': 'text/plain'
    }
  };
};

```

### Create the `convertToAudio` function

The `convertToAudio` function will trigger whenever the SNS topic receives a message, will
take the ID from the message, query DynamoDB for the post, convert the text to speech using
Polly, then save the audio to S3.

```bash
mkdir functions/convertToAudio
nano functions/convertToAudio/index.js
```

```javascript
const AWS = require('aws-sdk');
const fs = require('fs');

exports.handler = async (event, context) => {
  const id = event.Records[0].Sns.Message;

  console.log(`Text-to-speech function. Post ID in DynamoDB: ${id}`);

  const dynamodb = new AWS.DynamoDB({ endpoint: process.env.DYNAMODB_ENDPOINT });
  const params = {
    TableName: process.env.DYNAMODB_TABLE,
    KeyConditionExpression: "id = :id",
    ExpressionAttributeValues: {
      ":id": {
        S: id
      }
    }
  };

  const result = await dynamodb.query(params).promise();

  const { text, voice } = result.Items[0];

  // Truncate text to pass to Polly synthesize_speech,
  // since it can only transform text with about 1500 characters.
  // We are going to divide the text into approximately 1000-character blocks
  // and then merge the audio files together.
  let rest = text.S;
  const textBlocks = [];
  while (rest.length > 1100) {
    let begin = 0;
    let end = rest.substring(0, 1000).indexOf(".");

    if (end < 0) {
      end = rest.substring(0, 1000).indexOf(" ");
    }

    const textBlock = rest.substring(begin, end + 1);
    rest = rest.substring(end + 1).trim();
    textBlocks.push(textBlock);
  }

  textBlocks.push(rest);

  // For each block, invoke Polly API to convert text to audio
  const polly = new AWS.Polly();

  const promises = textBlocks.map(textBlock =>
    polly.synthesizeSpeech({
      OutputFormat: "mp3",
      Text: textBlock,
      VoiceId: voice.S
    }).promise());

  const responses = await Promise.all(promises);

  const streams = responses.map(a => a.AudioStream);

  const buffer = Buffer.concat(streams, streams.reduce((len, a) => len + a.length, 0));

  const s3 = new AWS.S3();

  const bucketParams = {
    Body: buffer,
    Bucket: process.env.BUCKET_NAME,
    Key: `${id}.mp3`,
    ACL: 'public-read',
    ContentType: 'audio/mpeg'
  };

  await s3.putObject(bucketParams).promise();

  const location = await s3.getBucketLocation({ Bucket: process.env.BUCKET_NAME }).promise();
  const region = location.LocationConstraint;

  const audioUrlBeginning = region ? `https://s3-${region}.amazonaws.com` : `https://s3.amazonaws.com`;

  const audioUrl = `${audioUrlBeginning}/${process.env.BUCKET_NAME}/${id}.mp3`;

  await dynamodb.updateItem({
    TableName: process.env.DYNAMODB_TABLE,
    Key: {
      id: {
        S: id
      }
    },
    UpdateExpression: "SET #statusAtt = :statusValue, #urlAtt = :urlValue",
    ExpressionAttributeValues: {
      ':statusValue': {
        S: 'UPDATED'
      },
      ':urlValue': {
        S: audioUrl
      }
    },
    ExpressionAttributeNames: {
      '#statusAtt': 'status',
      '#urlAtt': 'url'
    }
  }).promise();

  return {
    statusCode: 200,
    body: "",
    headers: {
      'Content-Type': 'text/plain'
    }
  };
};
```

**>> Next step:** [Write the AWS SAM Template](/ultimagriever/serverless-text-to-speech/wiki/Write-the-AWS-SAM-Template)
