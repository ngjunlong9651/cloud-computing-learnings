# 03 · Identity (IAM)

## What IAM does
**IAM (Identity and Access Management) decides who can do what to which resource.** Everything is **denied by default**; you grant permissions on purpose.

> **Like a school.** Users are student cards, groups are classes, policies list which rooms a card opens, and a role is a visitor pass that expires at the end of the day.

| Piece | What it is |
|---|---|
| **Root user** | The account owner. All-powerful. Protect it with MFA and never use it day to day |
| **User** | A person with a long-term login |
| **Group** | A bundle of users who get the same permissions (for example "data team") |
| **Role** | A set of permissions that a trusted person, service or other account can **borrow for a short time** |
| **Policy** | A JSON document listing which actions are allowed or denied on which resources |

## Reading a policy
```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::bank-docs/*"
}
```
Read it out loud: *"Allow reading objects from S3, but only in the bank-docs bucket."*

- **Effect:** Allow or Deny. An explicit **Deny always wins** over any Allow.
- **Action:** what can be done (`s3:GetObject`, `dynamodb:Query`, `bedrock:InvokeModel`).
- **Resource:** which thing, by its ARN (Amazon Resource Name).
- **Condition** (optional): extra rules, like "only from our VPC endpoint" or "only with MFA".

## Roles instead of access keys
| The bad way: access keys in code | The good way: roles |
|---|---|
| A long-lived key pasted into a config file or GitHub | A role attached to the server, function or container |
| If it leaks, an attacker uses it until someone notices | AWS hands out temporary credentials that renew by themselves |
| You must store and rotate the secret | Nothing to store |

Where roles appear:
- **Apps:** a Lambda **execution role**, an EC2 **instance profile**, an ECS **task role**.
- **People:** single sign-on with the company login (IAM Identity Center), then switching into roles.
- **Across accounts:** account A trusts a role in account B, so B can do a specific job in A without sharing keys. FDEs often work in a customer's account this way, with a time limit and an audit trail.

The service that hands out temporary credentials is **STS** (Security Token Service).

## Least privilege
**Give each part only the permissions it needs, nothing more.**

- **Narrow actions:** "read objects", not "everything on S3". Never `*` in production.
- **Narrow resources:** one bucket, one table, one model.
- **Conditions:** only from our VPC endpoint, only with MFA.
- **Separate accounts** for dev, test and production, so a mistake in dev can't touch real data.
- **Check regularly:** IAM Access Analyzer finds unused permissions and anything shared outside the account.

The idea behind it is **blast radius**: if this one part were hacked, what could the attacker do? Least privilege keeps that answer small.

## Say it in the interview
> "Each component gets its own role with only the permissions it needs: the ingestion Lambda can read one bucket and write to one index, nothing else. There are no access keys in code, people log in through single sign-on, and production is in its own account."

## Quick test
1. Why is a role safer than an access key?
2. A policy allows `s3:*` and another denies `s3:DeleteObject`. Can the user delete?
3. What does "blast radius" mean?

<details><summary>Answers</summary>

1. Role credentials are temporary and never stored in code, so a leak expires quickly. 2. No: an explicit deny always wins. 3. How much damage one compromised credential or component could do.
</details>
