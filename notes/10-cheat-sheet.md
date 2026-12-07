# 10 · Cheat sheet (read on interview morning)

## The answer shape
**Clarify → draw → secure → harden → cost → customer outcome.** Always say *why*, plus one trade-off.

## Ten sentences
| Topic | Say |
|---|---|
| Availability | "At least two AZs, with a load balancer in front." |
| Network | "Only the load balancer is public; everything else is in private subnets." |
| Private access | "VPC endpoints, so traffic to S3 and Bedrock never crosses the internet." |
| Identity | "Roles, not keys, each with only the permissions it needs." |
| Compute | "The most managed option that fits: Lambda, then Fargate, then EC2." |
| Data | "SQL for transactions, DynamoDB for key lookups, a cache for hot reads." |
| Decoupling | "A queue between steps so spikes don't overwhelm workers." |
| Encryption | "Encrypted at rest with the customer's KMS key, TLS in transit." |
| Audit | "CloudTrail for who did what, CloudWatch for how it's running." |
| Cost | "Savings Plans for steady load, Spot for batch, budget alerts." |

## Service in one line
| Need | Service |
|---|---|
| Private network | VPC (public and private subnets, NAT gateway) |
| Firewall | Security groups (per resource, stateful), network ACLs (per subnet, stateless) |
| Reach AWS privately | VPC endpoints (gateway: S3, DynamoDB; interface: most others) |
| Who can do what | IAM roles and policies; single sign-on via IAM Identity Center |
| Virtual machine | EC2 (+ Auto Scaling group) |
| Containers | ECS on Fargate, or EKS |
| Functions | Lambda (≤ 15 minutes) |
| Files | S3 (objects), EBS (one server's disk), EFS (shared folder) |
| SQL | RDS / Aurora |
| Key-value | DynamoDB |
| Cache | ElastiCache |
| Search and vectors | OpenSearch (or a Bedrock Knowledge Base) |
| DNS / CDN / firewall | Route 53 / CloudFront / WAF |
| Front door | Application Load Balancer, API Gateway |
| Queue / broadcast / router / workflow | SQS / SNS / EventBridge / Step Functions |
| Keys / secrets | KMS / Secrets Manager |
| Health / audit / config / threats | CloudWatch / CloudTrail / Config / GuardDuty |
| GenAI | Bedrock (models, Knowledge Bases, Agents, Guardrails) |

## Numbers worth knowing
- S3 durability: designed for 99.999999999% (eleven nines).
- Lambda: up to 15 minutes per run, up to 10 GB memory.
- Spot: up to about 90% off; two minutes' warning before it's taken back.
- Aurora: six copies across three AZs.

## Pillars
Operational excellence · Security · Reliability · Performance efficiency · Cost optimisation · Sustainability
