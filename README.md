# Cloud Computing Learnings

My study notes on cloud computing with AWS, written so a 16-year-old could follow them. Built to prepare for the cloud computing round of an AWS Forward Deployed Engineer interview loop: talking level, not certification level.

For every service, the notes answer three questions: **what problem does it solve, when would I pick it, and what's the trade-off?** Each topic has an everyday analogy, a line to say in the interview, and a quick test.

Companion repo: [System Design Learnings](https://github.com/ngjunlong9651/system-design-learnings) (caching, queues, CAP and scaling, which these notes map onto AWS).

## Contents
| File | What it covers |
|---|---|
| [notes/00-how-to-study.md](notes/00-how-to-study.md) | Start here: three 45-minute sessions and how to test yourself |
| [notes/01-basics.md](notes/01-basics.md) | What the cloud is, IaaS/PaaS/SaaS, Regions and Availability Zones, shared responsibility |
| [notes/02-networking.md](notes/02-networking.md) | VPC, public and private subnets, NAT, security groups vs network ACLs, VPC endpoints |
| [notes/03-identity-iam.md](notes/03-identity-iam.md) | Users, groups, roles, policies, roles instead of keys, least privilege |
| [notes/04-compute.md](notes/04-compute.md) | EC2, ECS/Fargate, EKS, Lambda, and how to choose |
| [notes/05-storage-and-databases.md](notes/05-storage-and-databases.md) | S3, EBS, EFS; RDS/Aurora, DynamoDB, ElastiCache, OpenSearch, Redshift |
| [notes/06-connecting-services.md](notes/06-connecting-services.md) | Route 53, CloudFront, WAF, load balancers, API Gateway; SQS, SNS, EventBridge, Step Functions |
| [notes/07-security-and-monitoring.md](notes/07-security-and-monitoring.md) | KMS, TLS, Secrets Manager; CloudWatch, CloudTrail, Config, GuardDuty |
| [notes/08-reliability-and-cost.md](notes/08-reliability-and-cost.md) | Multi-AZ, RTO and RPO, disaster recovery, pricing models, Well-Architected pillars |
| [notes/09-question-bank.md](notes/09-question-bank.md) | 20 customer-style interview questions with spoken answers |
| [notes/10-cheat-sheet.md](notes/10-cheat-sheet.md) | One page to read on the morning of the interview |

## Slides
A 28-slide deck follows the same order: basics, networking, identity, compute, data, connecting services, security, reliability and cost, then a bank example, how to answer, ten sentences to say out loud, and a quiz. The source (one HTML file per slide plus `deck.css` and `deck.json`) is in [slides/](slides/).

## Licence
My own notes, shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Not affiliated with or endorsed by Amazon Web Services. Service names are AWS's; limits and prices change, so check the AWS documentation before relying on a number.
