# Serverless To-Do List API on AWS

A simple serverless REST API that lets users manage a to-do list through standard CRUD operations (Create, Read, Update, Delete). The entire application runs on AWS managed services, so there are no servers to provision or maintain. Everything in this project stays within the AWS Free Tier.

This project was built as a graduation project for the **AWS Solutions Architect Associate** program.

## Table of Contents

- [Solution Overview](#solution-overview)
- [Architecture Diagram](#architecture-diagram)
- [AWS Services Used](#aws-services-used)
- [API Endpoints](#api-endpoints)
- [Request and Response Examples](#request-and-response-examples)
- [Project Structure](#project-structure)
- [Deployment Guide](#deployment-guide)
  - [Prerequisites](#prerequisites)
  - [1. Create the DynamoDB Table](#1-create-the-dynamodb-table)
  - [2. Create the IAM Role](#2-create-the-iam-role)
  - [3. Create the Lambda Functions](#3-create-the-lambda-functions)
  - [4. Set Up API Gateway](#4-set-up-api-gateway)
  - [5. Deploy the Frontend to S3](#5-deploy-the-frontend-to-s3)
  - [6. Set Up CloudWatch Monitoring](#6-set-up-cloudwatch-monitoring)
- [Testing](#testing)
- [Cost](#cost)
- [Cleanup](#cleanup)
- [Learning Outcomes](#learning-outcomes)
- [Author](#author)

## Solution Overview

The goal of this project is to build a fully functional REST API without managing any infrastructure. Users interact with a simple web frontend hosted on Amazon S3. When they add, view, update, or delete a to-do item, the frontend sends requests to Amazon API Gateway, which triggers the appropriate AWS Lambda function. Each Lambda function talks to a DynamoDB table to store and retrieve data.

The result is a lightweight, cost-effective, and highly available application that scales automatically with demand.

## Architecture Diagram

![Architecture Diagram](./architecture-diagram.png)

**How it works:**

1. The user opens the web app hosted on **Amazon S3** (Static Website Hosting).
2. The frontend sends HTTP requests to **Amazon API Gateway**, which exposes the REST endpoints.
3. API Gateway triggers the appropriate **AWS Lambda** function for each operation (GET, POST, PUT, DELETE).
4. Each Lambda function reads from or writes to **Amazon DynamoDB**, a fully managed NoSQL database.
5. **IAM Roles** control what each Lambda function is allowed to do.
6. **Amazon CloudWatch** automatically collects logs and metrics from every Lambda invocation.

## AWS Services Used

| Service | What it does in this project |
|---|---|
| **Amazon API Gateway** | Exposes the REST API endpoints and routes requests to Lambda |
| **AWS Lambda** | Runs the backend logic for each CRUD operation |
| **Amazon DynamoDB** | Stores the to-do items as documents in a NoSQL table |
| **Amazon S3** | Hosts the static frontend (HTML/CSS/JS) as a website |
| **AWS IAM** | Provides the Lambda functions with scoped permissions |
| **Amazon CloudWatch** | Captures logs, metrics, and alarms for monitoring |

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/todos` | Retrieve all to-do items |
| `POST` | `/todos` | Create a new to-do item |
| `PUT` | `/todos/{id}` | Update an existing to-do item |
| `DELETE` | `/todos/{id}` | Delete a to-do item by ID |

## Request and Response Examples

### Create a To-Do

**Request:**

```
POST /todos
Content-Type: application/json

{
  "title": "Study for the AWS exam"
}
```

**Response (201 Created):**

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "title": "Study for the AWS exam",
  "completed": false,
  "createdAt": "2026-04-24T10:30:00.000Z"
}
```

### Get All To-Dos

**Request:**

```
GET /todos
```

**Response (200 OK):**

```json
[
  {
    "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "title": "Study for the AWS exam",
    "completed": false,
    "createdAt": "2026-04-24T10:30:00.000Z"
  }
]
```

### Update a To-Do

**Request:**

```
PUT /todos/a1b2c3d4-e5f6-7890-abcd-ef1234567890
Content-Type: application/json

{
  "title": "Study for the AWS exam",
  "completed": true
}
```

**Response (200 OK):**

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "title": "Study for the AWS exam",
  "completed": true,
  "createdAt": "2026-04-24T10:30:00.000Z"
}
```

### Delete a To-Do

**Request:**

```
DELETE /todos/a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

**Response (200 OK):**

```json
{
  "message": "Todo deleted",
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

## Project Structure

```
serverless-todo-api/
├── README.md                        # Project documentation (this file)
├── architecture-diagram.png         # Solution architecture diagram
├── lambda/
│   ├── createTodo/
│   │   └── index.mjs               # Lambda handler for creating a to-do
│   ├── getTodos/
│   │   └── index.mjs               # Lambda handler for listing all to-dos
│   ├── updateTodo/
│   │   └── index.mjs               # Lambda handler for updating a to-do
│   └── deleteTodo/
│       └── index.mjs               # Lambda handler for deleting a to-do
└── frontend/
    └── index.html                   # Static web frontend (hosted on S3)
```

## Deployment Guide

### Prerequisites

- An AWS account ([sign up for free](https://aws.amazon.com/free))
- AWS Management Console access
- A basic understanding of the AWS Console UI

> **Note:** All services used in this guide are covered by the AWS Free Tier. No additional cost is expected for light usage.

### 1. Create the DynamoDB Table

1. Open the [DynamoDB console](https://console.aws.amazon.com/dynamodb).
2. Click **Create table**.
3. Set the **Table name** to `TodosTable`.
4. Set the **Partition key** to `id` (type: `String`).
5. Leave the sort key empty.
6. Under **Table settings**, keep the defaults (On-demand capacity mode).
7. Click **Create table** and wait for the status to show **Active**.

### 2. Create the IAM Role

1. Open the [IAM console](https://console.aws.amazon.com/iam) and go to **Roles**.
2. Click **Create role**.
3. Select **AWS service** as the trusted entity, then choose **Lambda**.
4. Attach these two managed policies:
   - `AmazonDynamoDBFullAccess`
   - `AWSLambdaBasicExecutionRole`
5. Name the role `TodoLambdaRole`.
6. Click **Create role**.

### 3. Create the Lambda Functions

You need to create four Lambda functions. For each one:

1. Open the [Lambda console](https://console.aws.amazon.com/lambda).
2. Click **Create function** and choose **Author from scratch**.
3. Set the **Runtime** to `Node.js 20.x`.
4. Under **Permissions**, choose **Use an existing role** and select `TodoLambdaRole`.
5. Paste the code from the matching file in the `lambda/` folder of this repository.
6. Click **Deploy**.

Repeat this process for each function:

| Function Name | Source File |
|---|---|
| `createTodo` | [`lambda/createTodo/index.mjs`](./lambda/createTodo/index.mjs) |
| `getTodos` | [`lambda/getTodos/index.mjs`](./lambda/getTodos/index.mjs) |
| `updateTodo` | [`lambda/updateTodo/index.mjs`](./lambda/updateTodo/index.mjs) |
| `deleteTodo` | [`lambda/deleteTodo/index.mjs`](./lambda/deleteTodo/index.mjs) |

### 4. Set Up API Gateway

1. Open the [API Gateway console](https://console.aws.amazon.com/apigateway).
2. Click **Create API** and choose **REST API** (not the private one).
3. Name it `TodoAPI` and click **Create API**.
4. Create a resource called `/todos`:
   - Add a **GET** method, integrated with the `getTodos` Lambda function (enable Lambda Proxy Integration).
   - Add a **POST** method, integrated with the `createTodo` Lambda function.
5. Under `/todos`, create a child resource called `{id}`:
   - Add a **PUT** method, integrated with `updateTodo`.
   - Add a **DELETE** method, integrated with `deleteTodo`.
6. Enable **CORS** on both `/todos` and `/todos/{id}`.
7. Click **Deploy API**, create a new stage called `prod`, and click **Deploy**.
8. Copy the **Invoke URL**. You will need it for the frontend.

### 5. Deploy the Frontend to S3

1. Open the [S3 console](https://console.aws.amazon.com/s3).
2. Click **Create bucket** and give it a globally unique name (e.g., `todo-app-yourname-2026`).
3. Uncheck **Block all public access** (and confirm).
4. Create the bucket, then go to **Properties** > **Static website hosting** > **Enable**.
5. Set the **Index document** to `index.html` and save.
6. Go to **Permissions** > **Bucket policy** and paste the following (replace `YOUR-BUCKET-NAME`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

7. Open `frontend/index.html` from this repository.
8. Replace `YOUR_API_ID` in the `API` variable with your actual API Gateway Invoke URL.
9. Upload the file to the S3 bucket.
10. Your app is now live at the **Bucket website endpoint** (found in the Static website hosting section).

### 6. Set Up CloudWatch Monitoring

CloudWatch starts collecting Lambda logs automatically thanks to the `AWSLambdaBasicExecutionRole` policy. To add a simple error alarm:

1. Open the [CloudWatch console](https://console.aws.amazon.com/cloudwatch).
2. Go to **Alarms** > **Create alarm**.
3. Select the **Lambda > By Function Name > Errors** metric for any of your functions.
4. Set the condition to **Greater than 0**.
5. Optionally, add an SNS topic to get email notifications when errors occur.

You can also browse your Lambda logs under **Log groups** > `/aws/lambda/<function-name>`.

## Testing

You can test the API using `curl`, Postman, or any HTTP client.

**Create a to-do:**

```bash
curl -X POST https://YOUR-API-URL/prod/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Learn AWS"}'
```

**Get all to-dos:**

```bash
curl https://YOUR-API-URL/prod/todos
```

**Update a to-do:**

```bash
curl -X PUT https://YOUR-API-URL/prod/todos/YOUR-TODO-ID \
  -H "Content-Type: application/json" \
  -d '{"title": "Learn AWS - Done!", "completed": true}'
```

**Delete a to-do:**

```bash
curl -X DELETE https://YOUR-API-URL/prod/todos/YOUR-TODO-ID
```

## Cost

This project is designed to run entirely within the AWS Free Tier:

| Service | Free Tier Allowance |
|---|---|
| AWS Lambda | 1 million requests per month |
| Amazon DynamoDB | 25 GB of storage |
| Amazon API Gateway | 1 million API calls per month |
| Amazon S3 | 5 GB of storage |
| Amazon CloudWatch | 10 custom metrics, 10 alarms |

For a personal project with light traffic, you should not see any charges.

## Cleanup

When you are done with the project, make sure to delete all resources to avoid any unexpected charges:

1. **DynamoDB** - Delete the `TodosTable` table.
2. **Lambda** - Delete all four Lambda functions.
3. **API Gateway** - Delete the `TodoAPI`.
4. **S3** - Empty the bucket first, then delete it.
5. **IAM** - Delete the `TodoLambdaRole` role.
6. **CloudWatch** - Delete any alarms you created.

## Learning Outcomes

- Designed and deployed a scalable, event-driven serverless application on AWS.
- Built a REST API using API Gateway with Lambda Proxy Integration for stateless execution.
- Used DynamoDB as a fully managed NoSQL database with on-demand capacity.
- Hosted a static frontend on S3 with public access via Static Website Hosting.
- Applied least-privilege security principles using IAM roles and resource policies.
- Set up monitoring and alerting using CloudWatch Logs and Alarms.

## Author

**Khader Karaja**

Built as a graduation project for the AWS Solutions Architect Associate program.
