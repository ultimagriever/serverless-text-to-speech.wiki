Welcome to the Serverless Text-to-Speech tutorial. These examples
will help you create a totally serverless application that converts
any text to lifelike speech with any of the predefined voices available.

**Disclaimer:** you may be charged a few pennies on the dollar
while implementing this app. If these are the only charges made
against your AWS account, Amazon might simply waive the charges
and you won't be billed anything at all.

# First Steps - Python

### Assumptions

* You have basic Python knowledge
* You have an [AWS](https://aws.amazon.com/) account
* You have basic [React](https://reactjs.org) knowledge (if you
don't, you can do the [React APZ](https://github.com/jp7internet/react-apz) tutorial)

### Steps

1. [Create the functions](/ultimagriever/serverless-text-to-speech/wiki/Create-the-functions)
1. [Create the front-end](/ultimagriever/serverless-text-to-speech/wiki/Create-the-front-end)

# AWS SAM - Node.js

This tutorial had been originally written prior to Lambda supporting Node.js 8.10. Now
that it does, upon rewriting the app to conform to [AWS SAM](https://github.com/awslabs/serverless-application-model),
I have taken the liberty to also migrate the code to Node.js.

### Assumptions

All of the assumptions cited earlier apply, along with the following:

* You have JavaScript knowledge
* You know how Promises and `async/await` work

### Steps
1. [Write the functions codes](/ultimagriever/serverless-text-to-speech/wiki/Write-the-functions-codes)
1. [Write the AWS SAM Template](/ultimagriever/serverless-text-to-speech/wiki/Write-the-AWS-SAM-Template)
1. [Run and Deploy SAM Template](/ultimagriever/serverless-text-to-speech/wiki/Run-and-Deploy-SAM-Template)
