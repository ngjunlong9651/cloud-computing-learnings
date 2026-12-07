# 06 · Connecting services

## The front door: how a request reaches your code
```
User → Route 53 (DNS) → CloudFront + WAF → Load balancer or API Gateway → Your code
```

| Service | Job | Like |
|---|---|---|
| **Route 53** | DNS: turns a name like `app.bank.com` into an address | The phone book |
| **CloudFront** | A CDN: caches pages and files at edge locations near users | A convenience store near your home instead of the central warehouse |
| **WAF** | Web firewall: blocks common attacks like SQL injection and request floods | A bouncer at the door |
| **Application Load Balancer (ALB)** | Spreads web traffic over healthy servers or containers across AZs | A restaurant host seating people at free tables |
| **API Gateway** | A managed front door for APIs: checks who you are, limits request rates, then calls Lambda or a service | A ticket gate that checks your pass |

**Two classic patterns:**
- **Serverless API:** API Gateway → Lambda → DynamoDB.
- **Container app:** ALB → ECS on Fargate → Aurora.

This is the system design "how a request arrives" path (DNS, CDN, load balancer, app) with AWS names.

## Messaging: letting services talk without waiting on each other
| Service | Pattern | What it does | Like |
|---|---|---|---|
| **SQS** | Queue | Jobs wait in line; one worker takes each job | The bubble tea ticket rail |
| **SNS** | Broadcast (pub/sub) | One message pushed to many subscribers at once | A school PA announcement |
| **EventBridge** | Event router | Events matched by rules and sent to the right target; also runs schedules | The school office sorting mail to the right teacher |
| **Step Functions** | Workflow | Runs steps in order, with retries, branches, waits and human approval | A recipe checklist |

### SQS details worth knowing
- **Standard queue:** very high throughput, delivers **at least once**, order not guaranteed. So make workers **idempotent** (safe to run the same job twice).
- **FIFO queue:** keeps order and avoids duplicates, at lower throughput.
- **Dead-letter queue (DLQ):** messages that failed several times go here to be inspected, instead of being retried forever.
- **Visibility timeout:** while a worker processes a message, it's hidden from other workers; if the worker crashes, the message reappears.

### Which to use
- One job, one worker, smooth out spikes: **SQS**.
- One event, many different reactions (email the customer **and** update analytics): **SNS** (often SNS → several SQS queues, called fan-out).
- Route events by their content, or react to AWS and SaaS events: **EventBridge**.
- A business process with several steps, retries and a human approval: **Step Functions**.

## Say it in the interview
> "Uploads go onto an SQS queue so a spike can't overwhelm the workers, and failed jobs land in a dead-letter queue. The multi-step review process runs in Step Functions, with a human approval step before anything is written to production."

## Quick test
1. One order event must trigger an email and an analytics update. SQS or SNS?
2. Why make SQS workers idempotent?
3. What's a dead-letter queue for?

<details><summary>Answers</summary>

1. SNS (fan out to both, often via one SQS queue each). 2. Standard queues can deliver a message more than once. 3. Holding messages that keep failing, so you can inspect them instead of retrying forever.
</details>
