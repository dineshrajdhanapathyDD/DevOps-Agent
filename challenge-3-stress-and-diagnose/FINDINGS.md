# Challenge 3: Stress & Diagnose ⭐⭐⭐

> **Difficulty:** Hard | **Status:** Completed

## The Scenario
A small EC2 server (`challenge3-stress`) has become **painfully slow**. Users are complaining, dashboards look unhappy, and an alarm has gone red but nobody knows why. The server isn't misconfigured in any obvious way; something is *running* on it.

![stress-diagnose-diagram.drawio.png](https://images.tomarkdown.dev/uploaded/0dxvqb3otmv7cpgs.png)

Your job: use **AWS DevOps Agent** to diagnose the slowdown, identify what's eating the resources, and bring the server back to health. The README won't tell you the cause investigate and find it.

---

## Summary of Findings

| Item | Details |
|------|---------|
| **Root Cause** | CloudFormation UserData script launches infinite bash busy-loops (`while true; do :; done`) on boot, saturating all CPU cores |
| **Fix Applied** | Terminated runaway processes with `sudo pkill -9 -f "while true; do :; done"` |
| **Result** | CPU dropped from 100% to 0.65%, alarm returned to OK state |

---

## Prerequisites

- Finish Setup.md
- Deploy into the same AWS account and Region your Agent Space monitors (us-east-1)

---


## Steps

### 1. Create the infrastructure

**Option A - AWS CLI (fastest).** From this challenge's folder, run:
```bash
aws cloudformation deploy \
  --stack-name challenge-3 \
  --template-file template.yaml \
  --capabilities CAPABILITY_IAM \
  --region us-east-1
```


created/updated stack - challenge-3.

![challenge-3 stack create.png](https://images.tomarkdown.dev/uploaded/eybpk4qc33l90z3o.png)

Successfully created/updated stack - challenge-3.

![Success created stack.png](https://images.tomarkdown.dev/uploaded/2o74v7hxb66hru0f.png)

---
>**Option B - Console (point-and-click).**
>1. Console search → **CloudFormation** → **Create stack** → **With >new resources (standard)**.
>   > ⚠️ Pick **"standard"**, NOT "With existing resources (import >resources)" — the import option throws a `DeletionPolicy` error.
>2. **Choose an existing template** → **Upload a template file** → >**Choose file**.
>3. Upload this file:
>   ```
>   May-2026/challenge-3-stress-and-diagnose/template.yaml
>   ```
>4. **Next** → Stack name: `challenge-3` → **Next** → **Next**.
>5. Tick **"I acknowledge… IAM resources"** → **Submit**. Wait for >**CREATE_COMPLETE** (~2 min).

>The server starts misbehaving on its own the moment it boots — you don't need to break anything. Give it ~2 minutes, then the alarm `challenge3-high-cpu` will go red.

---

### 2. Investigate with the agent
1. Open the **DevOps Agent** web app → **Chat**.
2. Ask it to investigate the slow server, for example:
   ```
   My EC2 instance challenge3-stress is slow and its alarm is firing.
   Investigate the cause and tell me how to fix it.
   ```
3. Read the agent's diagnosis. Work out *what* is overloading the instance and *what it recommends*.



# Investigation summary

## Impact

### challenge3-high-cpu alarm in ALARM state - CPU at 100%

EC2 instance i-09a3ac1d7a0f3a12e (challenge3-stress, t3.micro) has CPUUtilization sustained at 100% since approximately 2026-06-29T04:00:00Z. The alarm 'challenge3-high-cpu' transitioned from OK to ALARM at 04:06:19Z. CPU credits are fully exhausted (balance=0) and the instance is accumulating surplus credits (11.75 by 04:05). The instance launched at 03:58:49Z and CPU spiked from ~47% to 100% within 1-2 minutes of boot.

*Started: 2026-06-29T04:00:00Z*

## Root causes

### CloudFormation UserData script launches infinite bash busy-loops on boot

The CloudFormation stack 'challenge-3' deploys the EC2 instance with a UserData script that intentionally saturates all CPU cores on boot. The script runs: `for i in $(seq $(nproc)); do setsid bash -c 'while true; do :; done' >/dev/null 2>&1 < /dev/null & done`. On a t3.micro (2 vCPUs), this spawns 2 detached infinite bash busy-loops using `setsid` to persist after cloud-init completes. Each loop executes `while true; do :; done` (a no-op loop consuming 100% of one CPU thread). This immediately drives CPUUtilization to 100%, exhausts the t3.micro's CPU credit balance (which starts at 0 for new instances and earns only 0.2 credits/minute), and forces the instance into surplus credit borrowing mode. The sustained 100% CPU causes the 'challenge3-high-cpu' alarm threshold (>70% for 2 consecutive 1-minute periods) to breach.


![Ivestigation time line.png](https://images.tomarkdown.dev/uploaded/cd3eniypx5dzqpi1.png)


![root cause.png](https://images.tomarkdown.dev/uploaded/zzmaizvk1dvjv8uc.png)



### 3. Apply the fix (required)
1. Connect to the server to act on the agent's findings: Console → **EC2** → **Instances** → `challenge3-stress` → **Connect** → **Session Manager** tab → **Connect**.
   > Session Manager greyed out? Wait ~1 minute after the stack finishes — the instance needs a moment to register.
2. Use what the agent found to bring CPU back to normal (for example, stop the runaway work it identified).
3. Watch the alarm `challenge3-high-cpu` return to green, then ask the agent to confirm the instance has recovered.

---

## Devops Agent Output:

## Terminate infinite bash busy-loop processes on EC2 instance i-09a3ac1d7a0f3a12e to restore normal CPU utilization

EC2 instance i-09a3ac1d7a0f3a12e (challenge3-stress, t3.micro) in AWS account 466742534146 has sustained 100% CPU utilization since 2026-06-29T04:00:00Z, triggering CloudWatch alarm 'challenge3-high-cpu'. Root cause analysis identified that the CloudFormation stack 'challenge-3' deploys the instance with a UserData script that intentionally launches infinite bash busy-loops on boot. The script spawns 2 detached processes (one per vCPU) running 'while true; do :; done', which immediately saturates CPU and exhausts the t3.micro's CPU credit balance. This is a pre-existing configuration issue in the CloudFormation template (deployed at 2026-06-29 03:56:15Z) requiring code changes. Immediate operational mitigation involves terminating the busy-loop processes via AWS Systems Manager to restore CPU to normal levels, while a permanent fix requires updating the CloudFormation template to remove the problematic UserData script.

### Immediate mitigation

### Step 1: Prepare

Identify current system status before any changes.

1.1 Document current EC2 instance configuration before mitigation

`aws ec2 describe-instances --instance-ids i-09a3ac1d7a0f3a12e --region us-east-1`

![create instance.png](https://images.tomarkdown.dev/uploaded/nf7kusigv52ukoo8.png)

![describe instances.png](https://images.tomarkdown.dev/uploaded/w7un2b072aaplcs3.png)

1.2 Document CloudFormation stack configuration

`aws cloudformation describe-stacks --stack-name challenge-3 --region us-east-1`

![cloudformation stack configure.png](https://images.tomarkdown.dev/uploaded/wiwveta13rlzjqgh.png)


### Step 2: Pre-validate

Test the preconditions to ensure your system is ready for the change.

2.1 Verify current CPU utilization is at 100% before mitigation

`aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=InstanceId,Value=i-09a3ac1d7a0f3a12e --start-time 2026-06-29T04:00:00Z --end-time 2026-06-29T04:15:00Z --period 60 --statistics Average --region us-east-1`

![cloudwatch metrics.png](https://images.tomarkdown.dev/uploaded/58kpu0etm2rtggrf.png)

2.2 Verify alarm is in ALARM state before mitigation

`aws cloudwatch describe-alarms --alarm-names challenge3-high-cpu --region us-east-1`

![Screenshot 2026-06-29 095750.png](https://images.tomarkdown.dev/uploaded/umlvq1oo33crdmmp.png)

### Step 3: Apply

Execute the change in your environment.

3.1 Terminate the infinite bash busy-loop processes causing CPU saturation -   (`while true; do :; done`) started from the EC2 **UserData** script.
-   This caused the `challenge3-high-cpu` CloudWatch alarm to trigger.

### Acted on the recommendation

terminated the runaway processes:

```
sudo pkill -9 -f "while true; do :; done"
```

After that:

-   `top` showed the instance was essentially idle (`100% id`), confirming the CPU load was gone.

![top.png](https://images.tomarkdown.dev/uploaded/zk462r13g8etwl65.png)

`aws ssm send-command --document-name AWS-RunShellScript --instance-ids i-09a3ac1d7a0f3a12e --parameters 'commands=["pkill -9 -f '\''while true; do :; done'\'''"]' --region us-east-1`



This operational fix terminates the busy-loop processes but does not prevent them from reappearing if the instance is rebooted, since the UserData script will re-execute on next boot. A permanent fix requires updating the CloudFormation template to remove the problematic UserData script.

### Step 4: Post-validate

Monitor system health and key metrics to confirm the change mitigated the issue.

4.1 Verify CPU utilization has dropped below 70% after terminating busy-loops

`aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=InstanceId,Value=i-09a3ac1d7a0f3a12e --start-time 2026-06-29T04:15:00Z --end-time 2026-06-29T04:30:00Z --period 60 --statistics Average --region us-east-1`

### CPU returned to normal
 CloudWatch metric showed:

-   **93.81%** (before mitigation)
-   **0.65%** (after mitigation)

This confirms the CPU utilization dropped well below the **70%** threshold.

![CPU utilization has dropped.png](https://images.tomarkdown.dev/uploaded/lxsxtou46zhelv4s.png)


4.2 Verify alarm has returned to OK state

`aws cloudwatch describe-alarms --alarm-names challenge3-high-cpu --region us-east-1`

latest `describe-alarms` output shows:
![ OK state.png](https://images.tomarkdown.dev/uploaded/qtbk4aapsc35w49r.png)

### Rollback

When and how to revert to the previous state if problems occur.

Restore original system state by rebooting instance

`aws ec2 reboot-instances --instance-ids i-09a3ac1d7a0f3a12e --region us-east-1`

Rebooting the instance will cause temporary service interruption and re-execute the UserData script, which will restore the busy-loop processes and return CPU to 100% utilization.

### Next steps

### Agent-ready spec

Once this incident is resolved, implement these changes in your source code and infrastructure definitions. The below spec provides implementation guidance for development and automated agents.

Change requirements

1.  THE SYSTEM SHALL remove the CPU-saturating bash busy-loop commands from the EC2 instance UserData script in CloudFormation template

----
Copy spec

# Agent-ready spec

Once this incident is resolved, implement these changes in your source code and infrastructure definitions. The below spec provides implementation guidance for development and automated agents.

## Change requirements

1. **THE SYSTEM SHALL remove the CPU-saturating bash busy-loop commands from the EC2 instance UserData script in CloudFormation template**
   The CloudFormation stack 'challenge-3' contains a UserData script that intentionally spawns infinite bash busy-loops on boot using 'for i in $(seq $(nproc)); do setsid bash -c 'while true; do :; done' >/dev/null 2>&1 < /dev/null & done'. This code must be removed or replaced with benign initialization commands to prevent CPU saturation on instance launch. The UserData script should be modified to perform only necessary instance initialization tasks without launching background processes that consume CPU resources.
   
   **Acceptance criteria**
   • CloudFormation template 'challenge-3' UserData field no longer contains 'while true; do :; done' busy-loop commands
   • CloudFormation template 'challenge-3' UserData field no longer contains 'setsid bash' commands that spawn detached processes
   • Updated CloudFormation template validates successfully with cfn-lint
   • New EC2 instances launched from updated stack maintain CPU utilization below 10% during idle state
   • CloudWatch alarm 'challenge3-high-cpu' remains in OK state after deploying updated stack

![spec.png](https://images.tomarkdown.dev/uploaded/kqp7vb4fkc89scxc.png)
----


##  recovery  the `challenge3-high-cpu` alarm back to green :

- Open CloudWatch.
- In the left navigation pane, click Alarms → All alarms.
- Find the alarm named challenge3-high-cpu.

If the recovery is complete, you'll see:

🟢 State: OK (green)

![Ec2 alarm status.png](https://images.tomarkdown.dev/uploaded/9xribuw4y14ffnb0.png)

![Screenshot 2026-06-29 105946.png](https://images.tomarkdown.dev/uploaded/q580zxhaa2aejsgl.png)

AWS CLI

Run:

`aws cloudwatch describe-alarms --alarm-names challenge3-high-cpu --region us-east-1`

Look for this field:

"StateValue": "OK"

![events.png](https://images.tomarkdown.dev/uploaded/5hknskahpih8oz8x.png)

----

## Ask the agent: "how do I stop this from happening again?"

Let me check what the investigation has found so far so I can give you specific prevention advice.

The investigation found the root cause your CloudFormation stack's UserData script is launching infinite CPU busy-loops every time the instance boots. Here's how to prevent this from happening again:

## Prevention Steps

### 1. Fix the CloudFormation Template
Remove the busy-loop script from the `challenge-3` stack's UserData. This is the root fix without it, the problem will recur on every instance launch or reboot.

### 2. Add Proactive Monitoring
| What to Monitor | Why |
|-----------------|-----|
| **CPUCreditBalance alarm** | A drop toward 0 gives you early warning *before* the instance becomes completely saturated |
| **CPUUtilization alarm at lower threshold** | Your current alarm fires at 70% consider a warning alarm at 50% to catch issues earlier |

### 3. Process Controls
- **Require peer review of UserData changes** use CloudFormation change sets and review them before deployment
- **Audit UserData scripts** in your templates for runaway processes, infinite loops, or resource-intensive operations

### 4. Consider Credit Mode
Your `t3.micro` is in `unlimited` mode, which allowed it to accumulate surplus credits (and charges). For workloads that shouldn't burst heavily, switch to `standard` mode to cap CPU usage instead of incurring extra costs.

### 5. Automated Remediation (Optional)
Set up an **SSM Automation runbook** that automatically kills high-CPU processes when an alarm fires this provides a safety net while you fix the underlying issue.

---

**Key point:** Simply restarting or replacing this instance won't help the loops will re-launch on boot. You need to update the CloudFormation template first, then redeploy.

Would you like me to look at the current CloudFormation template to help you identify exactly what to change?

![Screenshot 2026-06-29 110403.png](https://images.tomarkdown.dev/uploaded/mtk9vy2b0o8s4d04.png)

----

## ⚠️ Destroy the infrastructure (cleanup — important, this one costs money)

Do this the moment you finish — EC2 bills by the hour.

**Option A - AWS CLI:**

Delete the CloudFormation stack
```bash
aws cloudformation delete-stack --stack-name challenge-3 --region us-east-1
```
This starts the deletion process and returns immediately.

Wait for deletion to complete
After the first command finishes, run:

```bash
aws cloudformation wait stack-delete-complete --stack-name challenge-3 --region us-east-1
```
This command waits until the stack has been completely deleted. It won't print anything if the deletion succeeds it simply returns to the prompt.

![Delete stack.png](https://images.tomarkdown.dev/uploaded/wa8hyzzbksph5opd.png)


>**Option B - Console:** CloudFormation → `challenge-3` → >**Delete** → confirm, wait for **DELETE_COMPLETE**.
>
>Then confirm **EC2 → Instances** shows the instance terminated.