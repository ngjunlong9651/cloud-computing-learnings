# 09 · Question bank: 20 customer-style questions

Answer each out loud in about 2 minutes **before** reading the suggested answer. Shape every answer the same way: **clarify, design, secure, harden, cost**, and end with the customer's outcome.

## Basics and networking

**1. "A bank wants to move an internal app to AWS. Where do you start?"**
> "I'd start with questions: what data it holds, which regulations apply, where the data must live, and how many users. Then a landing zone: separate accounts for dev, test and production, single sign-on, CloudTrail to a locked logging account. The app goes in a VPC across two AZs in the Singapore Region, with only the load balancer public. That way the guardrails exist before any data moves."

**2. "Why two Availability Zones and not one?"**
> "One AZ is one failure domain: a power or network problem there takes us down. Two AZs behind a load balancer means one can fail and users barely notice. The cost is a bit more infrastructure and some cross-AZ traffic, which is worth it for anything customer-facing."

**3. "The customer says no data may cross the public internet. How?"**
> "Private subnets with no internet gateway route for the app and data, VPC endpoints for AWS services: a gateway endpoint for S3 and interface endpoints for Bedrock, KMS and Secrets Manager. Then I'd add a bucket policy that rejects any request not coming through our endpoint, so even a mistake can't route around it. Staff reach it through the corporate network over a private connection like Direct Connect or a VPN."

**4. "Security group or network ACL?"**
> "Mainly security groups: they're attached to each resource, stateful and easy to reason about, and they can reference each other, like 'the database only accepts the app's security group'. Network ACLs are stateless and work at subnet level; I'd use them as a coarse second layer, for example to block a known bad address range."

## Identity

**5. "How does your Lambda get access to S3 securely?"**
> "Through its execution role, not an access key. The role's policy allows only the actions it needs, say reading objects in one bucket, and AWS gives the function temporary credentials automatically. Nothing secret is stored in the code, and the role's use shows up in CloudTrail."

**6. "A developer pasted an access key into GitHub. What do you do?"**
> "Deactivate and delete the key immediately, then check CloudTrail for anything it was used for and undo or contain that. Then fix the cause: replace long-lived keys with roles and single sign-on, turn on secret scanning in the repo, and use GuardDuty to flag unusual API activity. I'd also check whether the key had more permissions than it needed."

**7. "How would you let your team work in the customer's AWS account?"**
> "Cross-account roles: the customer creates a role that trusts our account, with only the permissions the project needs and ideally a session time limit. We log in with single sign-on and assume that role. Every action is in their CloudTrail, and they can revoke access by removing the trust."

## Compute

**8. "Lambda or containers for this API?"**
> "It depends on the traffic shape. Spiky or low traffic with short requests suits Lambda: it scales from zero and we pay per call. Steady all-day traffic, long requests or heavy libraries suit Fargate: no cold starts and better cost at constant load. For a chat API with streaming responses that runs all day, I'd lean Fargate."

**9. "Traffic jumps 10 times during a sale. How does your design cope?"**
> "The app servers are stateless behind a load balancer, so auto scaling adds containers based on CPU or request count. Slow work like sending emails goes onto SQS so the API stays fast. Hot reads are cached in ElastiCache and static files on CloudFront. I'd load-test before the sale and set scaling to start early rather than late."

**10. "When would you choose EC2?"**
> "When I need something the managed options don't give: GPUs for self-hosted models, a special operating system, licensed software tied to a machine, or very steady heavy load where reserved EC2 is cheapest. The cost is that we patch and manage it ourselves."

## Data

**11. "Where would you store chat history for a GenAI assistant?"**
> "DynamoDB, with the conversation ID as the key and timestamps for ordering. Lookups are by key, it scales without management, and a time-to-live setting can delete old conversations automatically to meet retention rules. If the bank needed reporting across conversations, I'd export to S3 and query it with Athena."

**12. "SQL or NoSQL for customer accounts?"**
> "SQL, so Aurora or RDS Postgres. Accounts need transactions, joins and strict consistency: a balance must never be half-updated. I'd use Multi-AZ for failover and read replicas if reporting queries got heavy."

**13. "How do you make the database survive a data centre failure?"**
> "RDS Multi-AZ: a synchronous standby in another AZ, with automatic failover in a minute or two. Plus automated backups with point-in-time restore, copied to another Region if the RPO and RTO require it."

## Connecting services

**14. "Document uploads arrive in bursts and processing takes a minute each. Design it."**
> "S3 upload triggers an event onto SQS. Workers, Lambda if each job is under 15 minutes or Fargate if longer, pull from the queue, process and write results. The queue absorbs bursts, failures retry and then go to a dead-letter queue, and workers are idempotent because a message can arrive twice. CloudWatch alarms on queue age so we know if we're falling behind."

**15. "SQS, SNS or EventBridge?"**
> "SQS when one job should be done by one worker and I want to smooth spikes. SNS when one event must reach many subscribers at once. EventBridge when I want to route events by their content to different targets, or react to AWS and SaaS events, or run schedules. Often they're combined, like SNS fanning out into several SQS queues."

## Security and monitoring

**16. "How do you encrypt everything, and prove it?"**
> "At rest with the bank's own KMS key on S3, the database, the vector store and backups; in transit with TLS everywhere. Proof: KMS key use is logged in CloudTrail, and AWS Config rules flag any resource created without encryption. The key policy limits which roles can decrypt."

**17. "The site is slow. How do you find out why?"**
> "CloudWatch first: latency and error metrics per component, to see whether it's the load balancer, the app, the database or the model call. Then traces, using X-Ray or the app's own tracing, to find the slow step in a single request. Fix the biggest contributor, often a missing cache, a slow query or an oversized prompt, and set an alarm so we hear about it before users do."

## Reliability, cost and GenAI

**18. "The bank's AWS bill doubled. What do you check?"**
> "Cost Explorer by service and by tag to find what grew. Usual suspects: idle or oversized servers, NAT gateway data, data transfer out, logs kept forever, and LLM token usage. Fixes: right-size, Savings Plans for steady load, VPC endpoints instead of NAT for S3, log retention limits, caching repeated LLM answers and shorter prompts. Then budgets with alerts so it doesn't happen again."

**19. "Design a private document Q&A assistant for a bank on AWS."**
> "Documents land in S3, encrypted with the bank's KMS key. An S3 event goes to SQS, and a Lambda chunks the files, creates embeddings with Bedrock, and stores them in OpenSearch with each document's access permissions as metadata. The app runs on Fargate in private subnets behind an ALB with WAF, and staff log in with the bank's single sign-on. For each question it retrieves only documents the user may see, calls Bedrock with Guardrails turned on, and returns an answer with citations. Everything reaches Bedrock, S3 and OpenSearch through VPC endpoints, so nothing crosses the internet. CloudTrail and CloudWatch cover audit and health, it's Multi-AZ, and an evaluation set runs before every release. Outcome: staff get cited answers in seconds instead of searching for an hour."

**20. "Walk me through your design against the Well-Architected pillars."**
> "Operations: everything is infrastructure as code with dashboards and runbooks. Security: private subnets, endpoints, least-privilege roles, KMS, CloudTrail. Reliability: Multi-AZ, a queue with a dead-letter queue, backups tested. Performance: caching and auto scaling, the right model size per task. Cost: Savings Plans for the steady API, budgets, token monitoring. Sustainability: managed and serverless services so we don't run idle machines."
