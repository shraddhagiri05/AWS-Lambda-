# AWS Lambda Serverless Project

### Project Overview
This is a serverless application built using AWS Lambda and Amazon S3 .
The project demonstrate how to trigger a Lambda function when a file is uploaded to an S3 bucket . The backend logic is written in python, and Lambda function can be tested through its Function URL.

### AWS Services Used 
1. AWS Lambda - serverless compute service where your Python code runs.

2. Amazon S3 (Simple Storage Seervice) - used as a trigger (whenever a file is uploaded, it invokes the Lambda function).

3. Lambda Function URL - provides a direct HTTP endpoint to test/invoke your Lambda function.

4. (Optional but usually involved) IAM(Identity and Access Management) - used in the background to give Lambda permission to access the S3 bucket.

## Project Workflow

1. Create Lambda Function - I created an AWS
Lambda function where the Python code will run in a serverless environment.

2. Configure S3 Trigger - I connected an S3 bucket to the Lambda function , so whenever a file is uploaded to the bucket , it automatically trigger the lambda.

3. Add Python file -I wrote the Python code inside the Lambda function. The code processes the event data that commes from the S3 bucket.

4. Generate the Test Function URL - I created a Lambda Function URL to directly test the function from the browser. This helped verify that the function is working correctly.

## Implementation Steps
## 1. Create S3 Bucket

  .  Go to the AWS Management Console - S3 - Create Bucket

    .Give it unique name and region

  ![](./img/s3bucket.png)


  ## 2. Create Lambda Function 

  .Navigate to AWS Lambda - Create Function

  .Choose author from scratch

  .Runtime: Python 3.11

  . Create Function

  ![](./img/Screenshot%202025-09-30%20154038.png) 

  ## 3. Add S3 Trigger

  . In lambda function - select Add Trigger

  . Choose S3

  . Save

  ![](./img/trigger.png)

  ## 4.  Configure Permission (IAM Role)

. Ensure the Lambda execution role has access to Amazon S3

. Attach policy like : AmazonS3ReadOnlyAccess or custom policy

## 5. Test the Function 

. Open the Function URL in a browser - check the output

![](./img/Screenshot%202025-09-30.png)


## Output


![](./img/Screenshot2025-09-30.png)


## Future Enhancement
. Multiple Triggers - Add other triggers like SNS or EventBridge in addition S3

. Authentication - Secure the Lambda Function URL using IAM roles or API Gateway.

## Conclusion

This project demonstrate a serverless AWS Lambda application triggered by S3 uploads. It uses Python for processing and can be tested via the Lambda Function URL. The project shoecase a simple , scalable.
