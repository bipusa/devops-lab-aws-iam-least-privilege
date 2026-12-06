# Submission

Fork URL: https://github.com/bipusa/devops-lab-aws-iam-least-privilege

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste your 7-row table from the "become Sam" part: action, your prediction, what actually happened.

**Your answer:**

| No. | Action                       | Prediction | Actual result                              |
| --- | ---------------------------- | ---------- | ------------------------------------------ |
| 1   | Open EC2-> Instances         | Allowed    | Allowed – Viewed nine instances.           |
| 2   | Launch EC2 instances         | Denied     | Denied – Missing `ec2:RunInstances`.       |
| 3   | List all S3 buckets          | Denied     | Denied – Missing `s3:ListAllMyBuckets`.    |
| 4   | Open uploads bucket directly | Allowed    | Allowed – Successfully opened the bucket.  |
| 5   | Upload and download a file   | Allowed    | Allowed – Uploaded/downloaded testfile.txt.|
| 6   | Open finance bucket          | Denied     | Denied – Missing `s3:ListBucket` access   |
| 7   | Open IAM Users               | Denied     | Denied – Missing `iam:ListUsers`.          |

### Q2. Paste the full AccessDenied error Sam got when launching an instance. Which part tells you *why* the action was denied? Rewrite it in your own words.

**Your answer:**

Instance launch failed

You are not authorized to perform this operation. User: arn:aws:iam::686699774218:user/sam-intern-bipusa is not authorized to perform: ec2:RunInstances on resource: arn:aws:ec2:us-east-1:686699774218:instance/* because no identity-based policy allows the ec2:RunInstances action.

The last part of the error message explain why this was denied because IAM user group (where we attached defined policy) to which Sam is added as a user has no permission set to run instances. Therefore, AWS denies the action by default.

### Q3. You found Sam's leaked key at 14:05. List, in order, the first four things you would do and explain why you deactivate before you delete.

**Your answer:**

1. First thing first, deactivate the access key immediately so that this secures from further damage.
2. I would check the last used status, which AWS service was accessed and in which Region.
3. I would also review the Access Advisor and CloudTrail logs to understand which services were accessed and if any unauthorised actions were performed.
4. Then after collection necessary information, I would permanently delete the key and remove the exposed credentials from GitHub repository.

Deactivating key before deleting is to immediate security from further damage and during the time collect necesssary usage and activities record for investigation. 

### Q4. **Tear down.** Paste the output of `./teardown-check.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

thapa@LAPTOP-3B7GEKI2:~/devops-lab-aws-iam-least-privilege$ ./teardown-check.sh
Checking account 686699774218, handle bipusa
PASS  IAM user sam-intern-bipusa is deleted
PASS  IAM group Clippy-Developers-bipusa is deleted
PASS  customer managed policy ClippyDeveloperPolicy-bipusa is deleted
PASS  no S3 bucket clippy-uploads-bipusa-NNNN is left
PASS  no S3 bucket clippy-finance-bipusa-NNNN is left

TEARDOWN VERIFIED (5/5) in account 686699774218












**Denied RunInstances – CloudTrail evidence**

```json
{
    "eventName": "RunInstances",
    "errorCode": "Client.UnauthorizedOperation",
    "errorMessage": "You are not authorized to perform this operation. User: arn:aws:iam::686699774218:user/sam-intern-bipusa is not authorized to perform: ec2:RunInstances on resource: arn:aws:ec2:us-east-1:686699774218:instance/* because no identity-based policy allows the ec2:RunInstances action.",
    "userIdentity": {
        "userName": "sam-intern-bipusa"
    }
}
```
