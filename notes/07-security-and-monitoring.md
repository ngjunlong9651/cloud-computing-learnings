# 07 · Security and monitoring

## Encryption
**Encrypt data at rest (saved on disk) and in transit (moving over the network).**

| What | Service | What it does | Like |
|---|---|---|---|
| At rest | **KMS** (Key Management Service) | Stores encryption keys, controls who can use them and logs every use | A key cabinet with a guard who writes down every time a key is borrowed |
| In transit | **TLS** (HTTPS) | Encrypts data moving between services and users; certificates from ACM | The padlock in your browser |
| Secrets | **Secrets Manager** | Holds passwords and API keys, hands them to apps at run time, can rotate them automatically | A safe that changes its own combination |
| Strictest cases | **CloudHSM** | A dedicated hardware key store only you control | Your own private vault |

**Customer managed keys:** the bank creates its own key in KMS and writes the key policy that decides who can use it. Disable the key and the data becomes unreadable. Every use of the key appears in CloudTrail, which answers the regulator's question: *"Who read this data, and how would we know?"*

**Envelope encryption** (for the curious): KMS encrypts a small data key; the data key encrypts your actual data. Big data never has to travel to KMS.

## Monitoring and audit
| Service | Answers | Like |
|---|---|---|
| **CloudWatch** | How is it running? Metrics, logs, dashboards and alarms (CPU, errors, latency) | A car dashboard |
| **CloudTrail** | Who did what, when, from where? A record of every API call | CCTV plus a visitor log book |
| **AWS Config** | How is everything set up, and does it break our rules? (for example "all buckets encrypted") | A building inspector |
| **GuardDuty** | Is anything suspicious happening? (a key used from an odd country, crypto mining) | A guard watching the cameras |
| **Security Hub** | One place to see security findings across accounts | The security control room |

**Easy to mix up:** "How would you know someone deleted a table?" → **CloudTrail**. "How would you know the site is slow?" → **CloudWatch**.

Good practice: send CloudTrail logs to a **separate, locked S3 bucket** (ideally in a separate security account) so nobody can quietly delete the evidence.

## For GenAI on AWS
- **Bedrock Guardrails:** filter harmful content, block topics, and mask personal data in prompts and responses.
- AWS states that Bedrock doesn't use your prompts and responses to train its models, and you can reach Bedrock through a VPC endpoint.
- Log prompts and responses (with personal data masked) for audit and evaluation.

## Say it in the interview
> "Everything is encrypted at rest with the bank's own KMS key and in transit with TLS. Secrets live in Secrets Manager, not in code. CloudWatch alarms on errors and latency, CloudTrail goes to a locked bucket for the auditors, and Config alerts if anyone turns encryption off."

## Quick test
1. Someone deleted a database table last night. Where do you look?
2. Where should a database password live?
3. Why would a bank want its own KMS key instead of the default one?

<details><summary>Answers</summary>

1. CloudTrail. 2. Secrets Manager (with rotation), fetched by the app's role at run time. 3. It controls the key policy, can disable the key, and gets an audit trail of every use.
</details>
