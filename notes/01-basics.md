# 01 · Basics

## What is the cloud?
**Renting computers by the minute instead of buying them.**

> **Like Grab vs owning a car.** You don't buy, insure or repair anything. You pay for the ride you take, and you can call ten cars at once when you need them.

The old way is **on-premises**: a company buys servers, puts them in its own data centre and guesses how much it will need years ahead. Guess too low and the site crashes; guess too high and money sits idle. The cloud removes the guess.

| Benefit | What it means |
|---|---|
| Pay as you go | No big upfront purchase; stop paying when you stop using it |
| Scale in minutes | Need 100 servers for a sale day? Get them now, return them tomorrow |
| Someone else runs the building | Power, cooling, hardware and physical security are the provider's job |

**Trade-off:** you depend on the provider, and a badly managed account can get expensive fast.

## The three service models
How much do you run yourself?

| Model | You manage | Provider manages | Like | AWS example |
|---|---|---|---|---|
| **IaaS** (infrastructure) | Operating system, patches, your app | Hardware, network | Renting an empty flat | EC2 |
| **PaaS** (platform) | Just your code or data | Servers, OS, scaling | A serviced apartment | Lambda, Fargate, RDS |
| **SaaS** (software) | Nothing; you just use it | Everything | A hotel room | Gmail, Salesforce |

**Rule of thumb:** the more managed the service, the less you patch and operate, but the less you can customise. Regulated customers often prefer managed services, because there's less for their own team to secure.

## Regions, Availability Zones and edge locations
> **Regions are cities. Availability Zones are separate buildings in each city.**

- **Region:** a geographic area with its own data centres, for example Singapore (`ap-southeast-1`). Your data stays in the Region you choose unless you move it.
- **Availability Zone (AZ):** one or more data centres with their own power and network, kilometres apart from the others in the same Region. Most Regions have three or more.
- **Edge location:** small sites close to users that cache content (used by CloudFront) so pages load fast everywhere.

**Why it matters:**
- Copies in two or three AZs survive a fire or power cut in one building. **Multi-AZ is the default answer for availability.**
- The Region decides where the data legally lives. A Singapore bank may need its data to stay in Singapore.
- **Multi-Region** is for disaster recovery or global users. It costs much more in money and complexity, so only suggest it when the customer needs it.

## Shared responsibility
> **AWS secures the cloud; you secure what you put in it.**

| AWS: security OF the cloud | You: security IN the cloud |
|---|---|
| Buildings, guards, hardware | Your data and who can access it (IAM) |
| The global network | Encryption choices |
| The virtualisation layer | Network rules (security groups) |
| The inside of managed services | Patching servers you run yourself (EC2) |

> **Like renting a condo.** Management fixes the lift and guards the gate. Locking your own door and not handing your key to strangers is on you.

The line moves with the service: on EC2 **you** patch the operating system; on Lambda or RDS, **AWS** does.

Most cloud breaches are customer mistakes, such as a public S3 bucket or an over-powerful access key. That's why good designs start with identity and network rules.

## Say it in the interview
> "I'd use managed services where possible, run across at least two Availability Zones in the Singapore Region, and remember that under shared responsibility, access control and encryption are on us, so I'd design those first."

## Quick test
1. What's the difference between a Region and an Availability Zone?
2. On EC2, who patches the operating system? On Lambda?
3. Why might a bank care which Region you pick?

<details><summary>Answers</summary>

1. A Region is a geographic area; an AZ is a separate data centre site inside it. 2. You on EC2; AWS on Lambda. 3. Data-residency rules can require the data to stay in a country.
</details>
