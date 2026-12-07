# 02 · Networking

## VPC: your own private network
> **A VPC (Virtual Private Cloud) is like a gated condo estate.** There's a fence around it, a main gate, blocks inside with different access, and guards. Nothing gets in unless you build a way in.

| Piece | What it is | Condo version |
|---|---|---|
| **VPC** | Your private network in one Region; you choose its address range | The estate |
| **Subnet** | A section of the VPC that sits in one Availability Zone | A block |
| **Route table** | Rules for where traffic from a subnet may go | The signposts |
| **Internet gateway** | The VPC's connection to the internet | The main gate |

A typical design: one VPC, spread over two or three AZs, with a **public** and a **private** subnet in each.

## Public vs private subnets
```
Internet → Internet gateway → Public subnet (load balancer, NAT) → Private subnet (app servers, database)
```
- **Public subnet:** has a route to the internet gateway. Only put things here that must be reached from outside, mainly the **load balancer**.
- **Private subnet:** no direct route in from the internet. **Apps and databases live here.**
- **NAT gateway:** a **one-way exit**. Servers in private subnets can go *out* (for example to download updates), but nobody outside can start a connection *in*.

> **Condo version:** the lobby faces the road (public). The residents' floors need a card (private). The NAT gateway is the mail-out slot: you can post letters out, but strangers can't walk in through it.

## Two firewalls: security groups and network ACLs
| | Security group | Network ACL |
|---|---|---|
| Guards | One server or resource | A whole subnet |
| Rules | Allow only | Allow **and** deny, checked in number order |
| Memory | **Stateful:** if a request was allowed in, its reply is allowed out automatically | **Stateless:** each direction is checked separately |
| Like | Your flat's door lock, which remembers who you let in | The guard at the block entrance with a list, checking everyone both ways |

**Neat trick:** a security group rule can point at *another security group*, for example "the database accepts traffic only from the app's security group on port 5432". Servers can come and go and the rule still holds.

In practice, teams rely mostly on security groups and use network ACLs only to block known bad addresses.

## VPC endpoints: reaching AWS services without the internet
**This is the most useful networking answer for banks.**

> **Like a private underground tunnel** from your condo straight into the mall, instead of walking along the public road.

Without an endpoint, a server in a private subnet that calls S3 or Bedrock goes out through the NAT gateway and over the public internet. With an endpoint, the traffic stays on the AWS network.

| Type | For | Cost |
|---|---|---|
| **Gateway endpoint** | S3 and DynamoDB only; added as a route in the route table | Free |
| **Interface endpoint** (PrivateLink) | Most other services, including Bedrock, Secrets Manager and KMS; appears as a private address in your subnet | Charged per hour and per GB |

Extra controls:
- An **endpoint policy** limits which buckets or actions can go through the tunnel.
- An **S3 bucket policy** can refuse any request that doesn't arrive through your endpoint.

## Say it in the interview
> "Everything runs in the customer's VPC across two AZs. Only the load balancer is in a public subnet; the app and database are in private subnets. Security groups only let the app talk to the database, and VPC endpoints mean traffic to S3 and Bedrock never crosses the internet."

## Quick test
1. Where do you put the database, and why?
2. What's the difference between a NAT gateway and an internet gateway?
3. Security group or network ACL: which one remembers allowed connections?
4. A bank says no data may cross the internet. What do you add?

<details><summary>Answers</summary>

1. A private subnet, so nothing on the internet can reach it directly. 2. The internet gateway lets traffic in and out of public subnets; a NAT gateway only lets private servers go out. 3. The security group (stateful). 4. VPC endpoints (gateway for S3 and DynamoDB, interface for Bedrock and others), plus bucket policies that only accept requests through the endpoint.
</details>
