# 08 · Reliability and cost

## Plan for failure
Things will break: a server, a data centre, occasionally a whole Region. Two numbers decide how much protection to pay for:

| Number | Question | Example |
|---|---|---|
| **RPO** (Recovery Point Objective) | How much data can we afford to lose? | "At most 5 minutes" means copies or backups at least every 5 minutes |
| **RTO** (Recovery Time Objective) | How long can we afford to be down? | "Back within 1 hour" decides how ready the spare setup must be |

**Always ask the customer for RTO and RPO instead of guessing.**

### Everyday failures: Multi-AZ
Run across at least two AZs, with a load balancer in front, auto scaling, and Multi-AZ databases. This covers most failures (a server, a rack, a data centre) and is the default answer.

### Disaster recovery across Regions
| Strategy | What it means | Cost | Recovery time |
|---|---|---|---|
| Backup and restore | Rebuild from backups in another Region | Cheapest | Hours |
| Pilot light | Data copied continuously; servers off until needed | Low | Tens of minutes |
| Warm standby | A small copy always running, scaled up in a disaster | Medium | Minutes |
| Multi-site active-active | Full copies serving users in two Regions | Highest | Near zero |

Most workloads need Multi-AZ plus backups. Only critical systems (say, a bank's payment system) justify active-active across Regions.

### Other reliability habits
- **Health checks** so the load balancer stops sending traffic to broken servers.
- **Retries with backoff** (wait a bit longer each time) for calls that fail briefly.
- **Infrastructure as code** (CloudFormation, CDK, Terraform) so you can rebuild everything the same way.
- **Test the recovery.** A backup you've never restored is a hope, not a plan.

## Cost
### Pricing models
| Model | What it is | Like | Use for |
|---|---|---|---|
| **On-Demand** | Pay by the second, no commitment | Taking a taxi | New or unpredictable workloads |
| **Savings Plans / Reserved** | Commit to a steady spend for 1 or 3 years for a big discount | A monthly MRT pass | Steady, always-on load |
| **Spot** | Spare capacity at up to about 90% off, but AWS can take it back with two minutes' warning | A cheap standby flight ticket | Work that can restart: batch jobs, training with checkpoints |

**Never** use Spot for something that can't be interrupted, like the only database server or a live customer API.

### Cheap habits
- Right-size: don't rent a big server for a small job.
- Switch off dev and test environments at night and on weekends.
- S3 lifecycle rules to move old files to cheaper storage.
- Cache repeated requests (including repeated LLM questions).
- Set **AWS Budgets** alerts and check **Cost Explorer**.

### Costs that surprise people
- **Data transfer out** of AWS costs money (data coming in is free).
- **NAT gateways** charge per hour and per GB; VPC endpoints for S3 and DynamoDB can avoid that traffic.
- **LLM tokens:** long prompts and big context windows add up quickly.

## The Well-Architected Framework
AWS's checklist for reviewing any design. Six pillars:

| Pillar | Question to ask |
|---|---|
| Operational excellence | Can we deploy, monitor and fix it easily? |
| Security | Least privilege, encryption, audit logs, private networking? |
| Reliability | Multi-AZ, backups, retries, tested recovery? |
| Performance efficiency | Right services and sizes, caching, scaling? |
| Cost optimisation | Paying only for what delivers value, with the right pricing model? |
| Sustainability | Using no more resources and energy than needed? |

**Good closing move in an interview:** walk the pillars in one sentence each, to show nothing was forgotten. It's AWS's own vocabulary.

## Say it in the interview
> "Multi-AZ covers everyday failures. For a Region-wide disaster, the bank's RTO and RPO decide whether we pay for backup-and-restore or a warm standby. Steady load goes on Savings Plans, batch jobs on Spot, and budget alerts make sure the bill never surprises anyone."

## Quick test
1. RPO or RTO: "we can lose at most 1 minute of transactions"?
2. When is Spot a bad idea?
3. Name the six Well-Architected pillars.

<details><summary>Answers</summary>

1. RPO. 2. For anything that can't be interrupted, because AWS can reclaim it with two minutes' warning. 3. Operational excellence, security, reliability, performance efficiency, cost optimisation, sustainability.
</details>
