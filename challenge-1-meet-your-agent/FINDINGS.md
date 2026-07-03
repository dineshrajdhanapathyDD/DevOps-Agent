# Challenge 1: Meet Your Agent ⭐

> **Difficulty:** Easy | **Status:** Completed

## Overview

Say hello to AWS DevOps Agent. Chat with it and ask about your AWS account  no breaking anything yet. This proves your free trial works.


![meet the agent.drawio.png](https://images.tomarkdown.dev/uploaded/317xsywn2jcurs7y.png)

## Prerequisites

- Finish SETUP.md  Should have an Agent Space called `bss-may-2026`

## Steps

1. Open the AWS DevOps Agent web app (the operator screen from setup).
2. Find the Chat box (usually "Chat with DevOps Agent").


----



---

## Findings




![Devops agent page Screenshot 2026-06-27 185142.png](https://images.tomarkdown.dev/uploaded/wka6vh89eenydlf6.png)


## 1. What resources do I have in this account?

Here's what I found in your AWS account (`466742534146`):

---

## Overview

**407 resources** across **5 regions** (us-east-1, us-east-2, ap-south-1, ap-southeast-1, global)

---

## Compute & APIs

| Service | Count | Highlights |
|---------|-------|------------|
| **Lambda Functions** | 29 | Mostly Python 3.12, spread across us-east-1 (19) and us-east-2 (10) |
| **API Gateway** | 5 | 3 HTTP APIs in us-east-1, 2 REST APIs in us-east-2 |
| **App Runner** | 1 | `serenova-backend` running in us-east-1 |
| **Amplify Apps** | 5 | Web frontends including SmartSafetyCompanion, Serenova, Flappy-Kiro |

## Data & Storage

| Service | Count | Highlights |
|---------|-------|------------|
| **DynamoDB Tables** | 20 | TurfArena (9), Safety Companion (4), RetailMind (3), Serenova (2), others |
| **S3 Buckets** | 11 | App data, CDK/SAM deployment assets, analytics |
| **ECR Repositories** | 2 | Container images for Serenova backend |

## Auth & Security

| Service | Count |
|---------|-------|
| **Cognito User Pools** | 1 (`SafetyCompanionUserPool`) |
| **IAM Roles** | 35 |
| **KMS Keys** | 15 |
| **Security Groups** | 22 |

## Monitoring & Infrastructure

| Service | Count |
|---------|-------|
| **CloudWatch Log Groups** | 86 |
| **CloudWatch Alarms** | 5 (for ai-serverless-app) |
| **CloudFormation Stacks** | 10 |
| **EventBridge Buses** | 6 |

---

## Applications Identified

| Application | Key Services |
|-------------|-------------|
| **AI Serverless App** | 8 Lambda functions, HTTP API, DynamoDB, Amplify, CloudWatch Alarms |
| **Safety Companion** | 7 Lambda functions, HTTP API, 4 DynamoDB tables, Cognito |
| **Serenova** | App Runner, Lambda, HTTP API, 2 DynamoDB tables, ECR |
| **RetailMind AI** | 7 Lambda functions, REST API, 3 DynamoDB tables, S3 |
| **TurfArena** | 9 DynamoDB tables, EventBridge, Lambda |
| **API Health Monitor** | 3 Lambda functions, REST API, DynamoDB |

---

A few things I noticed that might be worth looking into: there are MemoryDB/ElastiCache parameter groups but no active clusters, a Neptune parameter group in ap-south-1 with no cluster, and some security groups in ap-south-1 without associated compute  these could be leftover from deprovisioned resources.

Let me know if you'd like to dig deeper into any of these areas!



## Evidence
- [ ] Screenshot: the agent's reply

![Devops agent page Screenshot 2026-06-27 185142.png](https://images.tomarkdown.dev/uploaded/wka6vh89eenydlf6.png)

![que 1 output Screenshot 2026-06-27 185912.png](https://images.tomarkdown.dev/uploaded/6lwuf9jqyvir66a4.png)

![output 2 Screenshot 2026-06-27 185928.png](https://images.tomarkdown.dev/uploaded/ob1bf0lqpt4mqk0z.png)

----

## 2.   Is anything unhealthy right now?

Let me check the health of your infrastructure right now.

Great news **everything looks healthy!** 🟢

Here's the quick summary from the last 30 minutes:

| Service | Status |
|---------|--------|
| **CloudWatch Alarms** | None firing (all 3 regions) |
| **Lambda** (32 functions) | 0 errors, 0 throttles |
| **API Gateway** (5 APIs) | 0 5xx errors |
| **App Runner** (`serenova-backend`) | Running ✅ |
| **DynamoDB** (20 tables) | 0 throttles, 0 system errors |

Your `serenova-backend` App Runner service shows no traffic in this window it's either idle or seeing very low usage, which is normal if it's a dev environment.

Let me know if you'd like me to dig into latency trends or anything else!

- [ ] Screenshot: the agent's reply

![ 2 op- Screenshot 2026-06-27 191154.png](https://images.tomarkdown.dev/uploaded/2jxzaqm9b920vknz.png)


## 3. Give me a health summary of my environment.

Based on the health check I just ran a few minutes ago, here's your environment health summary:

---

## 🟢 Environment Health Summary

**Account:** 466742534146 | **As of:** 13:38 UTC (4 minutes ago)

### Overall Status: Healthy

All systems are operating normally with no errors, alarms, or throttling detected.

---

### By Service

| Service | Resources | Status |
|---------|-----------|--------|
| **CloudWatch Alarms** | 5 alarms | ✅ None firing |
| **Lambda** | 32 functions | ✅ 0 errors, 0 throttles |
| **API Gateway** | 5 APIs | ✅ 0 5xx errors |
| **App Runner** | 1 service | ✅ Running |
| **DynamoDB** | 20 tables | ✅ 0 throttles |

---

### By Application

| Application | Health |
|-------------|--------|
| **AI Serverless App** | ✅ Healthy |
| **Safety Companion** | ✅ Healthy |
| **Serenova** | ✅ Healthy (idle) |
| **RetailMind AI** | ✅ Healthy |
| **API Health Monitor** | ✅ Healthy |
| **TurfArena** | ✅ Healthy |

---

### Notes

- **Serenova backend** (App Runner) is running but showing no recent traffic — likely a dev environment or currently idle
- **ap-south-1** has minimal active resources (3 Lambda functions, no APIs or databases)



- [ ] Screenshot: the agent's reply


![3 op - Screenshot 2026-06-27 191458.png](https://images.tomarkdown.dev/uploaded/22x11hcvykrb36g8.png)

![3 op 1 Screenshot 2026-06-27 191508.png](https://images.tomarkdown.dev/uploaded/98rcni9asb25jsja.png)


# Ask a follow-up question

## Would you like me to check anything specific, like latency trends or recent deployments?

yes

## What would you like me to look into?

Check recent deployments

## Recent Deployments

No deployments in the last 7 days your environment has been stable. The most recent activity was about 4 weeks ago:

### Last Deployment Activity (May 27–31)

| Date | Application | What Changed | Status |
|------|-------------|--------------|--------|
| **May 31** | ai-serverless-app (frontend) | Amplify build README update | ✅ |
| **May 30** | ai-serverless-app (frontend) | 4 Amplify builds project updates | ✅ |
| **May 27** | ai-serverless-app (backend) | SAM deploy 8 Lambda functions + API Gateway | ✅ |

### Other Applications

| Application | Last Deploy | How Long Ago |
|-------------|-------------|--------------|
| RetailMind-AI | Apr 29 | ~2 months |
| Flappy-Kiro-game | Apr 1 | ~3 months |
| SmartSafetyCompanion | Mar 26 | ~3 months |
| Serenova | Mar 15 | ~3.5 months |

**Most active:** `ai-serverless-app` is your most recently developed application, with both backend (Lambda/API Gateway) and frontend (Amplify) updates in late May.

**Notable:** The Serenova App Runner service hasn't had a new container image pushed since it was created in March.

Let me know if you'd like to dig into any specific deployment or check latency trends!

- [ ] Screenshot: the agent's reply

![follow up op Screenshot 2026-06-27 191846.png](https://images.tomarkdown.dev/uploaded/h1tnxtwl2f2ozcoc.png)



## Topology view

![all project topology Screenshot 2026-06-27 192106.png](https://images.tomarkdown.dev/uploaded/bo7sc9a92yba3hav.png)


### Project - 1 AI serverless APP

![project 1 Screenshot 2026-06-27 192157.png](https://images.tomarkdown.dev/uploaded/6sle3m61u1wf5jva.png)


## Project - 2 RetailMindAI App

![project 2 Screenshot 2026-06-27 192301.png](https://images.tomarkdown.dev/uploaded/mm2l52wdp6yw8237.png)