# Task 4: ServerlessX – Event-Driven Image Processing Pipeline

![Architecture](docs/architecture.png)

## Services
S3, SQS (+ dead-letter queue), Lambda (Python), DynamoDB, IAM, CloudWatch, AWS SAM

## IAM (least privilege) – Lambda role
| Permission | Resource |
|---|---|
| s3:GetObject | upload bucket only |
| s3:PutObject | thumbnail bucket only |
| dynamodb:PutItem | ImageMetadata table only |
| sqs:ReceiveMessage, DeleteMessage, GetQueueAttributes | main queue only |
| logs:CreateLogGroup, CreateLogStream, PutLogEvents | own log group |

SQS queue policy: only the upload bucket may send messages to the queue.

## AI workflow
Gemini used for architecture design, IAM plan and cost estimate (see docs/).
ChatGPT used for Lambda code and debugging.
