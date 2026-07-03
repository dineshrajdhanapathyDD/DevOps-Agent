# Challenge 4: Bad Deploy Detective ⭐⭐⭐⭐

> **Difficulty:** Expert | **Status:** Completed

## The Scenario
An app (`challenge4-app-fn`) that reads from a DynamoDB table **used to work fine**. After a recent deploy, **every request fails** but when you open the code, it looks completely correct. The bug isn't where you'd expect. Something *around* the function changed during that deploy.

![bad-deploy-diagram.drawio.png](https://images.tomarkdown.dev/uploaded/8xn19f5nktvq5xq9.png)

Your job: use **AWS DevOps Agent** to find why a function with correct-looking code still fails on every run, and fix it. This one is harder on purpose the root cause is not in the code. The README won't tell you what it is.

---

## Summary of Findings

| Item | Details |
|------|---------|
| **Root Cause** | Lambda execution role missing `dynamodb:GetItem` permission — only had `AWSLambdaBasicExecutionRole` |
| **Fix Applied** | Added inline IAM policy granting `dynamodb:GetItem` on `challenge4-data` table |
| **Result** | Function returns product data successfully, alarm cleared |

---

## Prerequisites

- Finish Setup.md
- Deploy into the same AWS account and Region your Agent Space monitors (us-east-1)

---
## Steps

### 1. Create the infrastructure

**Option A — AWS CLI (fastest).** From this challenge's folder, run:
```bash
aws cloudformation deploy \
  --stack-name challenge-4 \
  --template-file template.yaml \
  --capabilities CAPABILITY_IAM \
  --region us-east-1
```

created/updated stack - challenge-4

![created/updated stack 2026-06-29 133240.png](https://images.tomarkdown.dev/uploaded/0u46xeqy67he3g3h.png)


Successfully created/updated stack - challenge-4.




---
>**Option B — Console (point-and-click).**
>1. Console search → **CloudFormation** → **Create stack** → **With new resources (standard)**.
>   > ⚠️ Pick **"standard"**, NOT "With existing resources (import resources)" — the import option throws a `DeletionPolicy` error.
>2. **Choose an existing template** → **Upload a template file** → **Choose file** and upload:
>   ```
>   May-2026/challenge-4-bad-deploy-detective/template.yaml
>   ```
>3. **Next** → Stack name: `challenge-4` → **Next** → **Next**.
>4. Tick **"I acknowledge… IAM resources"** → **Submit**. Wait for **CREATE_COMPLETE**.
---


### 2. Reproduce the failure
1. Console search → **Lambda** → open `challenge4-app-fn` → **Test** tab.


![challenge4-app-fn 2026-06-29 133620.png](https://images.tomarkdown.dev/uploaded/robl0med00ivfdvc.png)

2. Click **Test** (any event name, defaults are fine). It fails.

![Test fail 2026-06-29 133751.png](https://images.tomarkdown.dev/uploaded/9zytls6dxot2fudd.png)

## Error message

```
{
  "errorMessage": "An error occurred (AccessDeniedException) when calling the GetItem operation: User: arn:aws:sts::466742534146:assumed-role/challenge-4-AppRole-cHhA6ZiyIALD/challenge4-app-fn is not authorized to perform: dynamodb:GetItem on resource: arn:aws:dynamodb:us-east-1:466742534146:table/challenge4-data because no identity-based policy allows the dynamodb:GetItem action",
  "errorType": "ClientError",
  "requestId": "0b3aaf47-0833-44b9-8d52-a1d79b664d95",
  "stackTrace": [
    "  File \"/var/task/index.py\", line 11, in handler\n    resp = ddb.get_item(TableName=TABLE, Key={\"id\": {\"S\": \"1\"}})\n",
    "  File \"/var/lang/lib/python3.12/site-packages/botocore/client.py\", line 606, in _api_call\n    return self._make_api_call(operation_name, kwargs)\n",
    "  File \"/var/lang/lib/python3.12/site-packages/botocore/context.py\", line 123, in wrapper\n    return func(*args, **kwargs)\n",
    "  File \"/var/lang/lib/python3.12/site-packages/botocore/client.py\", line 1094, in _make_api_call\n    raise error_class(parsed_response, operation_name)\n"
  ]
}
```

3. Run it **3–4 times** so the failures register on the alarm `challenge4-app-fn-errors`.


![challenge4-app-fn-errors 2026-06-29 134346.png](https://images.tomarkdown.dev/uploaded/o5ismvlr5huoq86d.png)

4. Open the **Code** tab and read the function. Notice the code looks fine — so why is it failing?

![Code 2026-06-29 134554.png](https://images.tomarkdown.dev/uploaded/dz2pz029hx4xlv0g.png)

----

### 3. Investigate with the agent
1. Open the **DevOps Agent** web app → **Chat**.

2. Ask it to investigate, for example:
   ```
   My app challenge4-app-fn started failing on every request after a deploy, but the code looks correct. Investigate the root cause and tell me how to fix it.
   ```

![Ask 2026-06-29 141129.png](https://images.tomarkdown.dev/uploaded/gye4wj6jqbjonc6y.png)

3. Read the agent's investigation. Work out what changed that the code can't control.


![agent's investigation 2026-06-29 141452.png](https://images.tomarkdown.dev/uploaded/sjy49ichvabenm32.png)

## Root Cause Found: Missing IAM Permission

Your code is indeed correct the issue is that the Lambda's execution role is **missing the `dynamodb:GetItem` permission**.

### What's Happening

Every request fails with `AccessDeniedException` because:

1. The function tries to call `ddb.get_item()` on table `challenge4-data`
2. The execution role (`challenge-4-AppRole-cHhA6ZiyIALD`) only has `AWSLambdaBasicExecutionRole` attached (for CloudWatch Logs)
3. **No DynamoDB permissions were included** in the CloudFormation stack deployment

### How to Fix

**Quick fix via CLI** (immediate):
```bash
aws iam put-role-policy \
  --role-name challenge-4-AppRole-cHhA6ZiyIALD \
  --policy-name DynamoDBReadAccess \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Action": ["dynamodb:GetItem"],
      "Resource": "arn:aws:dynamodb:us-east-1:466742534146:table/challenge4-data"
    }]
  }'
```

![policy 2026-06-29 142644.png](https://images.tomarkdown.dev/uploaded/wpw4c7iktgrc58c4.png)


**Permanent fix** — update your CloudFormation template's `AppRole` resource:
```yaml
Policies:
  - PolicyName: DynamoDBReadAccess
    PolicyDocument:
      Version: "2012-10-17"
      Statement:
        - Effect: Allow
          Action:
            - dynamodb:GetItem
          Resource: arn:aws:dynamodb:us-east-1:466742534146:table/challenge4-data
```

⚠️ If you only apply the CLI fix, the next CloudFormation deployment will revert it so make sure to update the template too.




### 4. Apply the fix (required)
1. Use what the agent found to correct the problem - the fix is **not** a code change.
2. Run **Test** again — it should now succeed and the alarm `challenge4-app-fn-errors` should clear.
   > ℹ️ A healthy response returns the seeded product, e.g. `{"statusCode": 200, "body": "{\"item\": {\"id\": {\"S\": \"1\"}, \"product\": {\"S\": \"Builders Hoodie\"}, \"price\": {\"N\": \"49\"}}}"}`.


![Screenshot 2026-06-29 142824.png](https://images.tomarkdown.dev/uploaded/dmdato8h64ezaw4m.png)

----
<details>
<summary>🔒 Stuck on the fix? Click for the exact steps (spoiler)</summary>

The function's IAM role is missing permission to read the DynamoDB table. Grant it:

1. Console → **IAM** → **Roles** → search for the role attached to `challenge4-app-fn` (its name starts with `challenge-4-AppRole-`).
2. **Add permissions** → **Create inline policy** → **JSON** tab → paste:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": ["dynamodb:GetItem"],
         "Resource": "arn:aws:dynamodb:us-east-1:<YOUR_ACCOUNT_ID>:table/challenge4-data"
       }
     ]
   }
   ```
3. Name it `AllowReadChallenge4Table` → **Create policy**.
4. Back in Lambda, run **Test** again — it now returns the product.

</details>



----



3. Ask the agent to confirm the app is healthy again

![healthy 2026-06-29 143549.png](https://images.tomarkdown.dev/uploaded/vi6lako8o31tn2gl.png)


## ✅ Done 
- The agent has identified the real root cause (which is **not** in the function's code), **and**
- fix so the function succeeds and the alarm clears.

![alarm ok 2026-06-29 143323.png](https://images.tomarkdown.dev/uploaded/g4lpuge58buk01q7.png)


## Event

![Event 2026-06-29 144139.png](https://images.tomarkdown.dev/uploaded/plej28wmyhojq62j.png)

>## Hints
>- The code is genuinely correct. If a function with good code >still fails on every run, ask yourself: what does the function >need *besides* its code to do its job?
>- Point the agent at the alarm `challenge4-app-fn-errors`, the >function, **and** the resources it talks to.
>- Want the raw signal? Lambda → **Monitor** tab → **View >CloudWatch logs** and read the actual error message.
>- Agent says it can't find the function? Give resource discovery a >few minutes, and double-check your Agent Space covers this account >and Region (`us-east-1`).


---
## Bonus 
- Ask the agent how to prevent this class of problem from shipping in a future deploy.

![prevent 2026-06-29 143946.png](https://images.tomarkdown.dev/uploaded/oy4qsj7k05y2fyvw.png)

Great question — catching missing IAM permissions before they hit production is a common challenge. Here are a few practical approaches:

### 1. **Static Policy Analysis in CI/CD**
Use tools that scan your CloudFormation/Terraform templates for IAM gaps:
- **IAM Access Analyzer** - AWS native; can validate policies and check for overly permissive or missing permissions
- **cfn-guard** - AWS tool for policy-as-code rules (e.g., "every Lambda with a DynamoDB table reference must have GetItem permission")
- **checkov** or **tfsec** - open-source scanners that catch common misconfigurations

### 2. **Require Integration Tests Before Merge**
Add a CI step that deploys to a staging environment and runs a basic smoke test that exercises the actual code path (e.g., invoke the Lambda and confirm a 200 response). This would have caught the `AccessDeniedException` immediately.

### 3. **Use IAM Access Analyzer Policy Validation**
Before deploying, you can programmatically validate that a role has the permissions your code needs:
```bash
aws accessanalyzer validate-policy \
  --policy-document file://policy.json \
  --policy-type IDENTITY_POLICY
```

### 4. **Least-Privilege Templates with Explicit Dependencies**
Structure your IaC so that the Lambda resource explicitly references the DynamoDB table, and the role policy is derived from that reference. This makes it harder to forget the permission:
```yaml
# SAM example
MyFunction:
  Type: AWS::Serverless::Function
  Properties:
    Policies:
      - DynamoDBReadPolicy:
          TableName: !Ref MyTable  # Permission auto-derived from reference
```

### 5. **Pre-Deploy Checklist or PR Template**
Sometimes low-tech works a PR checklist item like "If adding a new AWS service call, did you add the IAM permission?" catches a surprising number of issues.

---

**My recommendation:** Start with integration tests in staging (catches this and many other issues) + cfn-guard rules for your most common patterns (Lambda + DynamoDB, Lambda + S3, etc.). That combination gives you good coverage without a lot of overhead.

Want me to help you draft a cfn-guard rule or a basic integration test for this function?


----

## ⚠️ Destroy the infrastructure (cleanup)

Do this as soon as you finish.

**Option A — AWS CLI:**
```bash
aws cloudformation delete-stack --stack-name challenge-4 --region us-east-1
aws cloudformation wait stack-delete-complete --stack-name challenge-4 --region us-east-1
```

![delete stack 2026-06-29 144355.png](https://images.tomarkdown.dev/uploaded/u8x6rbozhf0cdixp.png)

>**Option B — Console:** CloudFormation → `challenge-4` → >**Delete** → confirm, wait for **DELETE_COMPLETE** (this also >removes the `challenge4-data` DynamoDB table).

