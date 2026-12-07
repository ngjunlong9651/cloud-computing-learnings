# 04 · Compute

## Four ways to run code
From "you manage everything" to "just upload a function":

| Service | What it is | You manage | Like |
|---|---|---|---|
| **EC2** | A virtual machine | OS, patches, scaling | Renting a whole flat |
| **ECS on Fargate** | Run containers without managing servers | Your container | A serviced apartment |
| **EKS** | Managed Kubernetes | Your Kubernetes setup and containers | Running your own hotel chain |
| **Lambda** | Upload a function; it runs when an event arrives | Just the code | A Grab ride: only when needed |

Two words to know:
- **Container:** your app packed with everything it needs, so it runs the same anywhere (Docker).
- **Serverless:** servers still exist, but AWS runs them, scales them and patches them, and you usually pay only when your code runs.

## How to pick
**Start with the most managed option that fits the job.**

| If the workload is... | Pick | Because |
|---|---|---|
| Short and spiky (a file upload, an API call now and then) | Lambda | Scales from zero; pay per run |
| A web app or API running all day | ECS on Fargate | Steady load, no servers to patch |
| The team already runs Kubernetes | EKS | Reuse their skills and tools |
| Needs GPUs, a special OS or full control | EC2 | Choose any machine type |
| Jobs longer than 15 minutes | Fargate, AWS Batch or EC2 | Past Lambda's time limit |

**Lambda limits worth knowing:** up to 15 minutes per run and up to 10 GB of memory. The first call after it's been idle can be slower (a **cold start**). For steady heavy traffic, Lambda can cost more than containers.

## Scaling
- **EC2:** an **Auto Scaling group** adds or removes servers based on a metric, for example "keep average CPU near 60%", and replaces unhealthy ones.
- **Fargate:** service auto scaling adds or removes containers the same way.
- **Lambda:** scales automatically, one copy per request in flight, up to account limits.

Scaling out only works if the servers are **stateless**: any server can handle any request, because sessions and files live outside it (ElastiCache, DynamoDB, S3). See the stateless services note in the System Design Learnings repo.

## Say it in the interview
> "I'd use Lambda for the document-upload trigger because it's event-driven and short, and Fargate for the API because it runs all day. Neither has servers we need to patch. I'd only drop to EC2 if we need GPUs or a special setup."

## Quick test
1. A job runs for 40 minutes every night. Lambda or Fargate?
2. What's a cold start?
3. Why do servers need to be stateless for auto scaling?

<details><summary>Answers</summary>

1. Fargate (or Batch/EC2): Lambda stops at 15 minutes. 2. The extra delay when a function runs for the first time after being idle. 3. So any new server can handle any user; nothing important is lost when a server is removed.
</details>
