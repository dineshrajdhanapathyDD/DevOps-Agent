# AWS DevOps Agent — May 2026 Challenge Series

A hands-on series of challenges using **AWS DevOps Agent** to investigate, diagnose, and fix real infrastructure issues. Each challenge increases in difficulty, building your skills from basic agent interaction to expert-level debugging.

## Challenge Overview

| # | Challenge | Difficulty | Key Skills | Status |
|---|-----------|-----------|------------|--------|
| 1 | [Meet Your Agent](./challenge-1-meet-your-agent/FINDINGS.md) | ⭐ Easy | Agent basics, account exploration | Completed |
| 2 | [First Investigation](./challenge-2-first-investigation/FINDINGS.md) | ⭐⭐ Medium | Lambda debugging, CloudWatch alarms | Completed |
| 3 | [Stress & Diagnose](./challenge-3-stress-and-diagnose/FINDINGS.md) | ⭐⭐⭐ Hard | EC2 diagnostics, CPU analysis, SSM | Completed |
| 4 | [Bad Deploy Detective](./challenge-4-bad-deploy-detective/FINDINGS.md) | ⭐⭐⭐⭐ Expert | IAM permissions, DynamoDB, CloudFormation | Completed |
| 5 | [Build Your Own Agentic SRE](./challenge-5-build-your-own-agentic-sre/FINDINGS.md) | 🚀 Innovate | Design your own failure scenario | In Progress |

---

## Challenge Summaries

### Challenge 1: Meet Your Agent ⭐

**Goal:** Introduce yourself to the AWS DevOps Agent. Ask about your account resources, health status, and topology.

![meet the agent.drawio.png](https://images.tomarkdown.dev/uploaded/317xsywn2jcurs7y.png)

**What I Learned:**
- The agent can inventory all resources across regions (407 resources, 5 regions)
- It provides real-time health checks across Lambda, API Gateway, DynamoDB, App Runner
- Topology view maps out application architectures visually

---

### Challenge 2: First Investigation ⭐⭐

**Scenario:** A Lambda function `challenge2-broken-fn` fails on every invocation.

![investigation-diagram.drawio.png](https://images.tomarkdown.dev/uploaded/o3hhnocv0uid1oj8.png)

**Root Cause:** `NameError: name 'config' is not defined`  the code references a variable that was never declared.

**Fix:** Added an environment variable `VALUE` and updated the code to use `os.environ["VALUE"]`.

**Key Takeaway:** The agent can trace errors through CloudWatch Logs, identify the exact line of failure, and rule out other potential causes (timeout, memory, throttling).

---

### Challenge 3: Stress & Diagnose ⭐⭐⭐

**Scenario:** An EC2 instance `challenge3-stress` is at 100% CPU with alarms firing.

![stress-diagnose-diagram.drawio.png](https://images.tomarkdown.dev/uploaded/0dxvqb3otmv7cpgs.png)

**Root Cause:** CloudFormation UserData script launches infinite bash busy-loops on boot (`while true; do :; done`), spawning one per vCPU.

**Fix:** Terminated the runaway processes via `sudo pkill -9 -f "while true; do :; done"`. CPU dropped from 100% to 0.65%.

**Key Takeaway:** The agent can correlate CloudWatch metrics, inspect CloudFormation templates, identify the exact commands causing resource exhaustion, and provide step-by-step remediation with rollback plans.

---

### Challenge 4: Bad Deploy Detective ⭐⭐⭐⭐

**Scenario:** A Lambda function `challenge4-app-fn` with correct code fails on every request after a deploy.

![bad-deploy-diagram.drawio.png](https://images.tomarkdown.dev/uploaded/8xn19f5nktvq5xq9.png)

**Root Cause:** The Lambda execution role was missing `dynamodb:GetItem` permission — it only had `AWSLambdaBasicExecutionRole` for CloudWatch Logs.

**Fix:** Added an inline IAM policy granting `dynamodb:GetItem` on the `challenge4-data` table.

**Key Takeaway:** Not all bugs are in code. The agent can identify IAM permission gaps, compare what a function needs vs. what its role allows, and suggest both immediate CLI fixes and permanent CloudFormation changes.

---

### Challenge 5: Build Your Own Agentic SRE 🚀

**Goal:** Design your own failure scenario using the pattern: **create → break → diagnose → fix**.

**Status:** In Progress — see the [FINDINGS.md](./challenge-5-build-your-own-agentic-sre/FINDINGS.md) for ideas and template.

---

## Tools & Services Used

- **AWS DevOps Agent** - AI-powered investigation and diagnosis
- **CloudFormation** - Infrastructure as Code for deploying challenge stacks
- **CloudWatch** - Alarms, metrics, and logs
- **Lambda** - Serverless compute (Challenges 1, 2, 4)
- **EC2** - Virtual servers (Challenge 3)
- **DynamoDB** - NoSQL database (Challenge 4)
- **IAM** - Identity and access management (Challenge 4)
- **Systems Manager (SSM)** - Remote instance access (Challenge 3)

## Prerequisites

1. AWS account with DevOps Agent free trial activated
2. Agent Space configured (named `bss-may-2026`)
3. AWS CLI installed and configured
4. All challenges deployed to `us-east-1`

## Cleanup Reminder

Each challenge creates AWS resources that may incur costs. Always destroy infrastructure after completing a challenge:

```bash
aws cloudformation delete-stack --stack-name challenge-<N> --region us-east-1
aws cloudformation wait stack-delete-complete --stack-name challenge-<N> --region us-east-1
```

---

## References

- [AgentOps Chaos Lab - Full Project Repository](https://github.com/dineshrajdhanapathyDD/AgentOps-Chaos-Lab.git)
- [AWS DevOps Agent Documentation](https://docs.aws.amazon.com/devops-agent/)
- [AWS CloudFormation User Guide](https://docs.aws.amazon.com/cloudformation/)
- [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/)
- [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/cloudwatch/)
