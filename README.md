### Serverless Foundations 

<img width="2400" height="1442" alt="ServerlessFoundations" src="https://github.com/user-attachments/assets/479e9ecd-5052-46b5-a239-4a22132d645d" />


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

###  Securing Hybrid Access

<img width="2400" height="1328" alt="SecuringHybridAccess" src="https://github.com/user-attachments/assets/c02968f7-d0ac-494b-a45e-e8ef9b54a71d" />


This lab helped me understand how on-premises DNS and AWS DNS work together through forwarding rules, so on-prem clients resolve S3 domain names to a private endpoint instead of the public internet. I learned how Route 53 private hosted zones control which IP address a domain name resolves to, enabling private, secure communication over the Site-to-Site VPN connection.
