This section covers how to test your functions locally and how to deploy to AWS.

### SAM Local

[SAM Local Beta](https://github.com/awslabs/aws-sam-local) is a command line tool that leverages
[Docker](https://www.docker.com/) to simulate the Lambda environment. It interprets your SAM
template and spins up a Docker container to execute your functions.

#### Requirements

* Node.js installed
* Docker CE installed and started
* [DynamoDB Local](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html)

#### Installation

```bash
npm install -g aws-sam-local
```

Now you can access the SAM commands via `sam`.

```bash
sam -v
```

Start DynamoDB Local on your terminal, then open a new session and create your table.

```bash
java -jar DynamoDBLocal.jar

aws dynamodb create-table --table-name Posts --attribute-definitions AttributeName=id,AttributeType=S --key-schema AttributeName=id,KeyType=HASH --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5 --endpoint-url http://localhost:8000
```

#### Template Parameters

TODO

#### Running

To execute any given function, you can generate an event then invoke the function providing this event.
Alternatively, if your function is triggered by an API call, SAM can simulate the API and you
can perform calls against it.

To invoke a function:
```bash
sam local generate-event <event-type> [...params] | sam local invoke <logical name in the template> [...params]
```


