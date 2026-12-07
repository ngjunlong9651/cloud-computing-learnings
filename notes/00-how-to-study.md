# 00 · How to study

## The goal
You don't need to memorise every AWS service (there are over 200). An interviewer wants to hear that you can:
1. pick a sensible service for a job,
2. explain **why**, and
3. name **one trade-off**.

For a Forward Deployed Engineer, questions are usually customer-shaped: *"A bank wants to build X on AWS. How would you do it, and how do you keep it secure?"*

## Three sessions of about 45 minutes
| Session | Read | Slides | Afterwards you can explain |
|---|---|---|---|
| 1 | 01 Basics, 02 Networking, 03 Identity | 3 to 13 | Where things run and who is allowed in |
| 2 | 04 Compute, 05 Data, 06 Connecting services | 14 to 19 | What runs the code, where data lives, how parts talk |
| 3 | 07 Security and monitoring, 08 Reliability and cost, 09 Question bank | 20 to 28 | How to keep it safe, running and affordable |

## How to test yourself
After each session, close the notes and explain each topic out loud in **two sentences, using its analogy**, then say one trade-off. If you can't, re-read that topic.

Then answer five questions from the question bank out loud, timing yourself at 2 minutes each.

## How this links to system design
Most cloud services are system design ideas with an AWS name:

| System design idea | AWS service |
|---|---|
| Load balancer | Application Load Balancer |
| Stateless servers that scale out | Auto Scaling groups, Fargate, Lambda |
| Cache | ElastiCache, CloudFront |
| Queue and workers | SQS plus Lambda or Fargate |
| SQL vs NoSQL | RDS/Aurora vs DynamoDB |
| Replication across failure zones | Multi-AZ |
| Object storage | S3 |
