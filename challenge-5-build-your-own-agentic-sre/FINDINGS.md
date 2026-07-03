# Challenge 5: Build Your Own Agentic SRE 🚀

> **Difficulty:** Innovate | **Status:** In Progress

## Goal

Now you know the pattern: **create something → break it → ask the agent → fix it.** For this challenge, **invent your own break** and show the agent solving it.

## The Pattern

1. Deploy an AWS resource (Lambda, EC2, API Gateway, etc.)
2. Introduce a deliberate failure (misconfiguration, resource exhaustion, permission issue, etc.)
3. Use AWS DevOps Agent to diagnose the issue
4. Apply the fix based on the agent's findings
5. Document everything with screenshots

## Ideas for Your Own Break

| Idea | Service | Failure Type |
|------|---------|-------------|
| Timeout trap | Lambda | Set timeout to 1s with a 3s sleep |
| Memory crunch | Lambda | Allocate too little memory for a heavy operation |
| Wrong VPC | Lambda/RDS | Place Lambda in a VPC without NAT for external calls |
| Throttle storm | DynamoDB | Set provisioned capacity to 1 RCU and blast reads |
| Security group lock | EC2/RDS | Remove inbound rules after setup |

## Findings

*(Document your custom challenge findings here)*

### Root Cause

> (what the agent found)

### Fix Applied

> (what you changed to resolve the issue)

### Evidence

- [ ] Screenshot 1: the agent's diagnosis
- [ ] Screenshot 2: recovery — service healthy again

---

## References

- [AgentOps Chaos Lab Full Project Repository](https://github.com/dineshrajdhanapathyDD/AgentOps-Chaos-Lab.git)
- [Challenge 1: Meet Your Agent](../challenge-1-meet-your-agent/FINDINGS.md)
- [Challenge 2: First Investigation](../challenge-2-first-investigation/FINDINGS.md)
- [Challenge 3: Stress & Diagnose](../challenge-3-stress-and-diagnose/FINDINGS.md)
- [Challenge 4: Bad Deploy Detective](../challenge-4-bad-deploy-detective/FINDINGS.md)
