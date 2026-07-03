# Challenge 2: First Investigation ⭐⭐

> **Difficulty:** Medium | **Status:** Completed

## The Scenario
- A teammate deployed a small Lambda function called challenge2-broken-fn. Ever since it went live, every single run fails. Nobody has had time to look at it.


![investigation-diagram.drawio.png](https://images.tomarkdown.dev/uploaded/o3hhnocv0uid1oj8.png)

Your job: deploy the stack, trigger the function so it fails, then use AWS DevOps Agent to work out what is actually wrong and how to fix it. The README won't tell you the cause - that's the whole point. Go find it.

---

## Summary of Findings

| Item | Details |
|------|---------|
| **Root Cause** | `NameError: name 'config' is not defined` — the code references an undefined variable |
| **Fix Applied** | Added environment variable `VALUE` and updated code to use `os.environ["VALUE"]` |
| **Result** | Function succeeds, alarm cleared |

---

## Steps

1. Create the infrastructure

AWS CLI (fastest). From this challenge's folder, run:

```
aws cloudformation deploy \
  --stack-name challenge-2 \
  --template-file template.yaml \
  --capabilities CAPABILITY_IAM \
  --region us-east-1
```

created/updated stack - challenge-2.
![terminal Screenshot 2026-06-27 202047.png](https://images.tomarkdown.dev/uploaded/diqiwkqoln6g2w7q.png)


Successfully created/updated stack - challenge-2.

![console - Screenshot 2026-06-27 202319.png](https://images.tomarkdown.dev/uploaded/nt2lkhmy4dr9uul4.png)

----

>**Option B — Console (point-and-click).**
>1. In the Console search bar, type **CloudFormation** and open it.
>2. Click **Create stack** → choose **With new resources (standard)**.
   > ⚠️ **Pick "standard", NOT "With existing resources (import resources)".** The import option causes a `DeletionPolicy` / "Cannot execute a change set" error.
>3. Under **Prepare template**, choose **Choose an existing template**.
>4. Under **Template source**, choose **Upload a template file** → **Choose file** and upload:
   ```
   May-2026/challenge-2-first-investigation/template.yaml
   ```
>5. Click **Next**. Name the stack `challenge-2`. Click **Next**, then **Next** again.
>6. Tick the box **"I acknowledge that AWS CloudFormation might create IAM resources"**.
>7. Click **Submit**. Wait ~1 minute for **CREATE_COMPLETE**.


----

### 2. Reproduce the failure
1. Search **Lambda** in the Console, open the function `challenge2-broken-fn`.
2. Click the **Test** tab → **Test** button (any event name, defaults are fine).
3. Run it **3–4 times** so the failures register on the alarm `challenge2-broken-fn-errors`.

![0 Screenshot 2026-06-27 203800.png](https://images.tomarkdown.dev/uploaded/i7c382q4e7i22tir.png)

![1 Screenshot 2026-06-27 202715.png](https://images.tomarkdown.dev/uploaded/iglfvw1vpxs2u0be.png)

![2 Screenshot 2026-06-27 202736.png](https://images.tomarkdown.dev/uploaded/y5c3s5u9wa5fk7o4.png)

![3 Screenshot 2026-06-27 202930.png](https://images.tomarkdown.dev/uploaded/cafni0vmxysx4qr4.png)

![4 Screenshot 2026-06-27 203108.png](https://images.tomarkdown.dev/uploaded/6ajwdgjyyrhnhpoh.png)


### 3. Investigate with the agent
1. Open the **DevOps Agent** web app → **Chat**.
2. Ask it to investigate, for example:
   ```
   The Lambda function challenge2-broken-fn is failing on every invocation.
   Investigate and tell me the root cause and how to fix it.
   ```
3. Read the agent's investigation. Figure out the root cause from what it tells you.


ANS:

## I'll investigate the failing Lambda function `challenge2-broken-fn` to identify the root cause.

I'll investigate the failing Lambda function `challenge2-broken-fn` to identify the root cause.

## Root Cause

The Lambda function `challenge2-broken-fn` is failing with a **`NameError: name 'config' is not defined`** on every invocation.

The code at `index.py` line 4 tries to access `config["value"]`, but the `config` variable is never defined — it's not declared in the code, passed as an argument, or set via environment variables (which are currently empty).

```
[ERROR] NameError: name 'config' is not defined
  File "/var/task/index.py", line 4, in handler
    return {"result": config["value"]}
```

---

## How to Fix

You have a few options depending on how `config` should be provided:

**Option 1: Add an environment variable** and update the code to read it:
```python
import os
def handler(event, context):
    return {"result": os.environ["VALUE"]}
```
Then set `VALUE=<your-value>` in the Lambda environment variables.

**Option 2: Define `config` inline** in the code:
```python
config = {"value": "some-value"}
def handler(event, context):
    return {"result": config["value"]}
```

**Option 3: Retrieve from SSM/Secrets Manager** if this is sensitive configuration (requires adding the retrieval code and IAM permissions).

---

## What Ruled Out Other Causes

| Potential Issue | Status |
|-----------------|--------|
| Timeout | ❌ 4.94ms duration vs 10s limit |
| Memory | ❌ 36 MB used / 128 MB available |
| Throttling | ❌ No throttles |
| IAM permissions | ❌ Role is valid; no external calls attempted |
| Runtime/handler | ❌ Python 3.12 valid; handler path correct |

The function was last modified at 14:49 UTC — about 8 minutes before it failed — suggesting a recent deployment may have removed the `config` definition or was deployed without the required environment variable.

![dev agent ques: Screenshot 2026-06-27 203410.png](https://images.tomarkdown.dev/uploaded/p3tygx340sf24sea.png)


![ans 1 lambda broken error Screenshot 2026-06-27 203702.png](https://images.tomarkdown.dev/uploaded/0jnj34rj5mlrq57p.png)


![ans 2 trobleshoot Screenshot 2026-06-27 203710.png](https://images.tomarkdown.dev/uploaded/64lqz67k0rroybhx.png)



---


### 4. Apply the fix (required)
1. Use what the agent found to correct the problem in the Lambda **Code** tab.
2. Click **Deploy**, then **Test** again — it should now succeed and the alarm should return to green.
3. Ask the agent to confirm the function is healthy again.

ans:
Use a Lambda environment variable
```
import os

def handler(event, context):
    return {
        "result": os.environ["VALUE"]
    }
```

![lambda code Screenshot 2026-06-27 210322.png](https://images.tomarkdown.dev/uploaded/j37thpx7f0sq62xr.png)

In the Lambda console:

Open Configuration → Environment variables
Add:
Key: `VALUE`
Value: `Hello from AWS Lambda!`

![env Screenshot 2026-06-27 210259.png](https://images.tomarkdown.dev/uploaded/gb509nr6qvnl0azm.png)

Expected output:
```
{
  "result": "Hello from AWS Lambda!"
}
```
![test op Screenshot 2026-06-27 210545.png](https://images.tomarkdown.dev/uploaded/r18ql4zgqftkiqn7.png)


![monitor no fail Screenshot 2026-06-27 211252.png](https://images.tomarkdown.dev/uploaded/az2avl4p3gtffqdm.png)


![ask agent healthy Screenshot 2026-06-27 211856.png](https://images.tomarkdown.dev/uploaded/wrsvwjj19d8wsocg.png)

----

## ✅ Done 
- The agent has identified the root cause, **and**
- You've applied a fix so the function runs successfully and the alarm clears.


>## Hints
>- No answer yet? Run the **Test** a couple more times and wait a >minute — the agent needs to see the failures.
>- Point the agent at the alarm `challenge2-broken-fn-errors` if it >needs a starting point.
>- Want to see the raw signal yourself? Lambda → **Monitor** tab →  **View CloudWatch logs**.

## ⚠️ Destroy the infrastructure (cleanup)

Do this as soon as you finish.

**Option A — AWS CLI:**
```bash
aws cloudformation delete-stack --stack-name challenge-2 --region us-east-1
aws cloudformation wait stack-delete-complete --stack-name challenge-2 --region us-east-1
```

![delete stack Screenshot 2026-06-27 214241.png](https://images.tomarkdown.dev/uploaded/dj5g7od2y514huhl.png)


---
>**Option B — Console:** CloudFormation → select `challenge-2` → >**Delete** → confirm, wait for **DELETE_COMPLETE**.


----
