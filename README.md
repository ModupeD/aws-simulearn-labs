<img width="2400" height="1442" alt="ServerlessFoundations" src="https://github.com/user-attachments/assets/479e9ecd-5052-46b5-a239-4a22132d645d" />


Serverless Feedback Sentiment Function (AWS Lambda)

A small AWS Lambda function built with Python that classifies visitor feedback into a sentiment ("feeling") category based on an emoji selection, without provisioning or managing any servers. Built as part of AWS SkillBuilder's Serverless Foundations SimuLearn lab.

## Why serverless

This function runs on AWS Lambda, which means:

No servers to provision, patch, or scale manually
Billing only for actual compute time used per invocation (measured in milliseconds)
The client simply invokes the function and receives a response — AWS handles the rest of the execution environment


## What I learned
The AWS Lambda Python execution model: how event and context are passed into the handler, and how the return value becomes the synchronous response.
How to write, test, and deploy a Lambda function directly from the AWS Console, including using custom test events to validate different input combinations.
How to monitor logs via Cloudwatch
