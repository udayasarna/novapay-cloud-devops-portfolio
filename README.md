# NovaPay — AI-Agent-Driven Cloud Account Audit & Cost Mapping on AWS

**Role:** Cloud & DevOps Engineer · **Type:** hands-on engagement based on a real fintech scenario

A payments platform deployed in my own AWS account, in an engagement based on a real fintech scenario. I audited what really exists in
the account, what is managed as code and what it costs, directing a team of AI agents (Claude Code), read only.

![Solution architecture](architecture.png)

## The problem
The engineering lead's rule: "If it isn't in code, it doesn't exist." The question: what is really in this account,
what is in code, and what does it cost? The serverless core was deployed by a CloudFormation stack; a legacy EC2
payouts server, its security group and its disks were created by hand in the console.

## What I did (directing AI agents)
- Set up a team of role agents in Claude Code, each defined as a file in `.claude/agents/`, with a read-only
  `cloud-engineer` agent and its own limited IAM identity.
- Had the agent list every resource tagged `project=novapay` and compare it with the resources of the CloudFormation
  stack, to separate infrastructure as code from resources created by hand (drift outside the stack).
- Had it draw the account map, price every resource with AWS public prices and write the inventory with a monthly total.
- Reviewed every plan before approving it, checked the evidence myself, and decided the order of fixes.

## Results
- **Inventory:** about 30 resources deployed by the stack, and **4 created by hand with no code**: the legacy server, its
  security group, its 8 GB root disk and a 30 GB disk.
- **Cost:** [your monthly total from `infra/INVENTORY.md`] a month, of which [the 30 GB disk's cost] is a disk attached
  to nothing.
- **3 risks proven with evidence**, each with a recommendation:
  1. A **public S3 receipts bucket** (Block Public Access off, a bucket policy open to anyone): customer receipts
     readable by anyone with a link.
  2. **Part of the platform in no code the team owns:** it can't be reviewed or rebuilt the same way.
  3. A **forgotten 30 GB EBS disk**, attached to nothing and billed every month.
- **Decision:** [your order of fixes, for example: close the receipts bucket first, then bring the platform into
  infrastructure as code, then remove the unused disk, all through reviewed code].

## The account map
![Account map: in the stack (green) vs created by hand (orange)](account-map.png)

## Evidence
| What it shows | Screenshot |
|---|---|
| The agent's plan and my approval | ![plan](01-plan-and-go.png) |
| The agents and CLAUDE.md in the repo | ![agents](02-agents-and-claude-md.png) |
| The inventory with the cost per month and the total | ![inventory](04-inventory-costs.png) |
| The risks and my decision | ![decision](06-surprises-and-decision.png) |

## How it works
1. NovaPay runs in an AWS account, deployed by one CloudFormation stack, plus resources created by hand.
2. The agent works with its own limited, read-only IAM identity.
3. The `cloud-engineer` agent lists the account and compares it with the stack; I review its plan and approve.
4. I review the map, the inventory and the risks, decide what gets fixed first, and commit it all.

## What I learned
- [one thing about directing AI agents and reviewing their work]
- [one thing about infrastructure as code vs resources created by hand]
- [one thing about cost or risk in a cloud account]

## Stack
AWS (CloudFormation, S3, IAM, CloudFront, API Gateway, Lambda, DynamoDB, EventBridge, CloudWatch, EC2, EBS) · Claude
Code · AI agents · Mermaid · Git/GitHub

---
Udaya sarna  · https://www.linkedin.com/in/udayasarna/

Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).
