# Challenge 5: Build Your Own AgentOps Chaos Lab 🚀

> **Difficulty:** Innovate | **Status:** Completed

## Goal

The final challenge encouraged participants to go beyond troubleshooting a single AWS resource and design an **agentic AI-powered operations platform** capable of investigating complex, multi-service failures.

Instead of creating another isolated infrastructure issue, I built **AgentOps Chaos Lab** — a multi-agent chaos engineering platform where specialized AI agents collaborate to investigate deliberately injected failures across AWS services. The platform combines chaos engineering with agentic AI to detect incidents, correlate signals from CloudWatch, CloudTrail, Lambda, ECS, and IAM, identify root causes, and generate prioritized recovery plans.

## What I Built

### Multi-Agent Investigation System

| Agent | Role |
|-------|------|
| Infrastructure Agent | Monitors EC2, ECS, Lambda health and resource utilization |
| Security Agent | Analyzes IAM policies, security groups, and CloudTrail anomalies |
| Deployment Agent | Tracks CloudFormation drift, failed deployments, and rollback triggers |
| Cost Agent | Detects cost anomalies and resource waste patterns |
| MCP Health Agent | Monitors Model Context Protocol server health and connectivity |
| Recovery Agent | Generates prioritized runbooks and CLI remediation commands |

### Chaos Engine

A purpose-built engine capable of injecting real and simulated AWS failures:
- Lambda timeout and memory exhaustion
- IAM permission removal mid-operation
- Security group lockdown
- DynamoDB throttle storms
- ECS task failures and service instability

### Unified Incident Correlation

The platform correlates signals from multiple AWS services into unified incidents — connecting a Lambda error to an IAM policy change to a CloudFormation deployment, showing the full causal chain rather than isolated symptoms.

## Highlights

- Built a **multi-agent investigation system** with Infrastructure, Security, Deployment, Cost, MCP Health, and Recovery agents
- Created a **Chaos Engine** capable of injecting real and simulated AWS failures
- Correlated signals from multiple AWS services into unified incidents
- Generated automated recovery runbooks and CLI commands
- Validated investigation results against the **AWS DevOps Agent** for comparison and confidence

## How It Extends Challenges 1–4

| Challenge | Approach | Challenge 5 Evolution |
|-----------|----------|----------------------|
| #1 Meet Your Agent | Single-service exploration | Multi-service topology mapping |
| #2 First Investigation | One Lambda error | Cross-service error correlation |
| #3 Stress & Diagnose | One EC2 CPU issue | Multi-resource exhaustion patterns |
| #4 Bad Deploy Detective | One IAM permission gap | Full deployment pipeline analysis |
| #5 AgentOps Chaos Lab | — | AI-orchestrated incident response |

This project moves from **AI-assisted troubleshooting** to **AI-orchestrated incident response**.

## Repository

**Full source code, architecture, and documentation:**

[AgentOps Chaos Lab — GitHub Repository](https://github.com/dineshrajdhanapathyDD/AgentOps-Chaos-Lab.git)

---

## References

- [AgentOps Chaos Lab — Full Project Repository](https://github.com/dineshrajdhanapathyDD/AgentOps-Chaos-Lab.git)
- [Challenge 1: Meet Your Agent](../challenge-1-meet-your-agent/FINDINGS.md)
- [Challenge 2: First Investigation](../challenge-2-first-investigation/FINDINGS.md)
- [Challenge 3: Stress & Diagnose](../challenge-3-stress-and-diagnose/FINDINGS.md)
- [Challenge 4: Bad Deploy Detective](../challenge-4-bad-deploy-detective/FINDINGS.md)
