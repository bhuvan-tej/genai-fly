# AWS IAM for beginners

The examples use account `123456789012` and Region `us-east-1`; substitute your own account ID.

## What IAM does

AWS Identity and Access Management (IAM) controls access to AWS resources. When a principal makes a request, AWS evaluates whether that **principal** may perform an **action** on a **resource**. For example, can a Lambda execution role perform `s3:GetObject` on `employees.json` in a particular bucket?

IAM is a global service, although the resources referenced by its policies can be regional.

## Identities: users, groups and roles

| Identity | Purpose |
| --- | --- |
| Root user | The account's original identity. Protect it with MFA and reserve it for tasks that require it; do not use it for everyday work. |
| IAM user | An identity in the account, with permissions granted by policies. Use a separate identity for each person rather than sharing credentials. |
| IAM group | A collection of IAM users. Attach a policy to the group to grant its members permissions. |
| IAM role | An identity with permissions that trusted people, applications or AWS services can assume using temporary credentials. A role is not associated with a permanent password or access key. |

For human access, AWS recommends federated identities, such as IAM Identity Center, where practical. For Lambda, use an **execution role** instead of placing access keys in the code or environment variables.

## Read a policy

An identity-based permissions policy is a JSON document. This example allows reading objects in one bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadEmployeeFiles",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::vs-lab-employees-123456789012/*"
    }
  ]
}
```

| Field | Meaning |
| --- | --- |
| `Version` | The policy language version, normally `2012-10-17`; it is not the date the policy was created. |
| `Statement` | One or more permission rules. |
| `Sid` | Optional label for a statement. |
| `Effect` | `Allow` or `Deny`. |
| `Action` | The API operation, such as `s3:GetObject`. |
| `Resource` | The ARN or ARNs to which the statement applies. |

Read this example as: allow `s3:GetObject` for objects in the specified bucket. The final `/*` matters: it identifies objects, not the bucket itself.

### Common actions

| Action | Meaning |
| --- | --- |
| `s3:GetObject` | Read an object. |
| `s3:PutObject` | Upload an object. |
| `s3:ListBucket` | List a bucket's contents; its resource is the bucket ARN, not an object ARN. |
| `dynamodb:PutItem` | Add or replace an item. |
| `dynamodb:GetItem` | Read an item by key. |
| `logs:PutLogEvents` | Write log events. |

`*` is a wildcard. For example, `s3:*` grants all S3 actions covered by the statement, not just reads. Prefer named actions and specific resources.

## ARNs: resource addresses

An Amazon Resource Name (ARN) identifies a resource. For example:

```text
arn:aws:dynamodb:us-east-1:123456789012:table/Employees
    │   │        │         │            └─ resource
    │   │        │         └─ account ID
    │   │        └─ Region
    │   └─ service
    └─ partition
```

| Resource | Example ARN |
| --- | --- |
| DynamoDB table | `arn:aws:dynamodb:us-east-1:123456789012:table/Employees` |
| S3 bucket | `arn:aws:s3:::vs-lab-employees-123456789012` |
| Objects in the bucket | `arn:aws:s3:::vs-lab-employees-123456789012/*` |
| IAM role | `arn:aws:iam::123456789012:role/s3-to-dynamodb-role` |

S3 bucket and object ARNs do not contain a Region or account ID; IAM role ARNs do not contain a Region.

## How AWS evaluates access

Requests are implicitly denied unless applicable policies grant access. An applicable explicit `Deny` overrides an `Allow`. In practice, permissions boundaries, organization policies, resource policies and other controls can also affect the result, so an identity policy's `Allow` alone does not guarantee access.

AWS managed policies are maintained by AWS and can be convenient for getting started. Customer managed policies are created and maintained in your account and can be tailored to the resources and actions your workload needs. Both can be attached to multiple identities.

## Roles: trust and permissions

A Lambda execution role has two different kinds of policy:

1. The **trust policy** identifies who can assume the role. Selecting the Lambda use case in the IAM console creates a trust policy for `lambda.amazonaws.com`, using `sts:AssumeRole`. The lab's example is [trust-policy.json](lab_lambda_s3_dynamodb/policies/trust-policy.json).
2. The **permissions policy** specifies what the assumed role can do. The lab attaches [permissions-policy.json](lab_lambda_s3_dynamodb/policies/permissions-policy.json).

Lambda obtains temporary credentials for its role; the AWS SDK discovers them automatically. The lab policy permits `s3:GetObject` for objects in one bucket, `dynamodb:PutItem` on one table, and the CloudWatch Logs actions needed to create logs and write events. Its logs statement uses `"Resource": "*"` for simplicity; the S3 and DynamoDB statements are scoped to the lab resources.

## Least privilege and access errors

Give each identity only the actions and resources it needs. For example, use `s3:GetObject` on the lab bucket's objects instead of `s3:*` on all buckets. Do not grant broad access merely to silence an error.

When an `AccessDenied` error occurs, look for:

1. **Principal:** Which user or assumed role made the request?
2. **Action:** Which operation was denied?
3. **Resource:** Does its ARN have the correct account, Region, name and, for S3 object access, `/*`?
4. **Reason:** Is the correct policy attached, is an allow missing, or is another applicable control denying access?

## Explore IAM in the console

These steps are read-only and do not require creating resources:

1. Sign in with an identity allowed to view IAM. Open **IAM → Policies**.
2. Search for `AmazonS3ReadOnlyAccess`, open it and inspect its **JSON**. Find `Effect`, `Action` and `Resource`; notice the broad resource wildcard.
3. Open **IAM → Roles**, select an existing role if one is available, and inspect **Trust relationships** to see who can assume it. Do not change the role.

For hands-on creation of a policy, role and Lambda function, follow the [console lab](Lab_Lambda_S3_to_DynamoDB.md). More advanced topics include policy conditions, resource-based policies, cross-account access, permissions boundaries and AWS Organizations service control policies.
