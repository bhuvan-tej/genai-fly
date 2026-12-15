# Console lab: load an S3 JSON file into DynamoDB with Lambda

Read the [IAM guide](02_AWS_IAM.md) first. The instructions below use the AWS Management Console and the files already in [lab_lambda_s3_dynamodb](lab_lambda_s3_dynamodb/); no AWS CLI is needed.

## What you will build

```text
S3 employees.json → Lambda test invocation → DynamoDB Employees
                              │
                              └→ CloudWatch Logs
```

You manually invoke Lambda with a test event containing a bucket and object key. The function reads the JSON array, writes each employee to DynamoDB and prints log messages. **Uploading a file does not automatically invoke the function** in this lab.

| Resource | Lab name |
| --- | --- |
| Region | US East (N. Virginia), `us-east-1` |
| DynamoDB table | `Employees`, partition key `emp_id` (String) |
| S3 bucket | `vs-lab-employees-<account-id>` or another globally unique name |
| IAM policy | `s3-to-dynamodb-policy` |
| IAM role | `s3-to-dynamodb-role` |
| Lambda function | `s3-to-dynamodb`, Python 3.14 |

## Before you start

- Sign in to an AWS account with an IAM Identity Center or IAM identity authorized to create and delete the resources below and pass the execution role to Lambda. Avoid using the root user.
- Use a disposable lab account or resources created specifically for this lab. Do not reuse or delete existing resources with these names. If names conflict, choose unique names and update every matching reference, including the policy and environment variable.
- Have the local [lab folder](lab_lambda_s3_dynamodb/) available so you can upload its data files and copy its function code and policy. You do not need to modify the original files.
- AWS usage can incur charges, depending on your account, free-tier eligibility and settings. Delete the lab resources when finished. Console labels may vary slightly.

### 0. Choose your account, Region and bucket name

1. In the console, open the account menu at the top right and note the **12-digit account ID**.
2. Select **US East (N. Virginia)** (`us-east-1`) in the Region selector. Use this same Region for DynamoDB, Lambda and CloudWatch throughout.
3. Choose `vs-lab-employees-<your-account-id>` as your bucket name. S3 bucket names are globally unique; if it is unavailable, choose another unique name and use it everywhere below.

The policy file hardcodes `us-east-1` and `Employees`. If you choose a different Region or table name, update the DynamoDB ARN in the policy and the Lambda environment variable accordingly.

### 1. Create the DynamoDB table

1. Open **DynamoDB → Tables → Create table**.
2. Enter table name `Employees` and partition key `emp_id`, type **String**. Do not add a sort key.
3. Choose the settings you want. To match the lab's CLI configuration, choose **Customize settings** and **On-demand** capacity. Review the settings and create the table.
4. Wait for the table status to become **Active**.

### 2. Create the bucket and upload the first file

1. Open **S3 → Buckets → Create bucket**. Choose a **General purpose** bucket in `us-east-1` and enter your unique bucket name.
2. Keep the default block-public-access settings enabled. Create the bucket.
3. Open the bucket → **Upload → Add files** and select [data/employees.json](lab_lambda_s3_dynamodb/data/employees.json). Upload it at the bucket root.
4. Confirm the object is listed as `employees.json`. The key is case-sensitive; if you upload into a folder, the key includes that folder.

### 3. Create the IAM permissions policy

1. Open [policies/permissions-policy.json](lab_lambda_s3_dynamodb/policies/permissions-policy.json) in a local text editor and copy its contents.
2. In your copy, replace `BUCKET_NAME` with your actual bucket name and `ACCOUNT_ID` with your 12-digit account ID. Keep the `/*` after the bucket name. If applicable, also update the DynamoDB Region and table name.
3. Open **IAM → Policies → Create policy**. Select the **JSON** editor and replace its contents with your edited policy.
4. Choose **Next**, name the policy `s3-to-dynamodb-policy`, and create it.

The policy allows reading objects in your bucket, writing items to the `Employees` table and creating/writing CloudWatch logs. The logs statement uses `Resource: "*"` for this beginner lab. A policy by itself does not grant Lambda access until it is attached to a role.

### 4. Create the Lambda execution role

1. Open **IAM → Roles → Create role**.
2. Choose **AWS service** as the trusted entity and **Lambda** as the use case, then choose **Next**. The console creates the Lambda trust relationship.
3. Search for `s3-to-dynamodb-policy`, select it, and choose **Next**.
4. Enter role name `s3-to-dynamodb-role` and create the role.
5. Open the role. Under **Permissions**, confirm your policy is attached; under **Trust relationships**, confirm the principal includes `lambda.amazonaws.com`.

The equivalent trust policy is in [policies/trust-policy.json](lab_lambda_s3_dynamodb/policies/trust-policy.json); you do not need to paste it when choosing the Lambda use case.

### 5. Create and configure the Lambda function

1. Open **Lambda → Functions → Create function → Author from scratch**.
2. Enter `s3-to-dynamodb` and choose **Python 3.14**. If it is not offered in your Region, choose an available supported Python runtime.
3. Expand **Change default execution role**, select **Use an existing role**, and choose `s3-to-dynamodb-role`. Create the function. If the new role cannot yet be assumed, wait briefly and retry.
4. On the **Code** tab, open `lambda_function.py` in the console editor. Replace its contents with the complete contents of the local [lambda_function.py](lab_lambda_s3_dynamodb/lambda_function.py), then choose **Deploy**.
5. Confirm the runtime handler is `lambda_function.lambda_handler` under **Code → Runtime settings**.
6. Under **Configuration → Environment variables → Edit**, add `TABLE_NAME` with value `Employees`, then save.
7. Under **Configuration → General configuration → Edit**, set the timeout to **30 seconds** and save.
8. Under **Configuration → Permissions**, confirm the function uses `s3-to-dynamodb-role`.

The runtime includes Boto3; no dependency package is needed for this lab. The code reads `TABLE_NAME`, downloads the object, parses JSON numbers as `Decimal` for DynamoDB, and calls `PutItem` for each employee. An existing item with the same `emp_id` is **replaced**; writes before a failure are not rolled back.

### 6. Run the first test

1. In the function, open **Test**, create a new test event named `load-employees`, and replace the event JSON with the following. Substitute your actual bucket name:

   ```json
   {
     "bucket": "vs-lab-employees-123456789012",
     "key": "employees.json"
   }
   ```

2. Save the event and choose **Test**. Expand the execution results.
3. Expect a successful response:

   ```json
   {
     "file": "employees.json",
     "items_written": 3
   }
   ```

### 7. Check the table and logs

1. Open **DynamoDB → Tables → Employees → Explore table items**. Run or refresh the scan. The three items should have keys `E1001`, `E1002` and `E1003`.
2. Open **Lambda → s3-to-dynamodb → Monitor → View CloudWatch logs**, then open the latest log stream. Look for `Reading s3://...` and lines such as `Saved E1001 Anita`.

The supplied data contains Anita in HR, Ravi in Finance and Sana in IT. Strings and numbers are stored as DynamoDB string and number attributes.

### 8. Load the second file

1. Open your S3 bucket and upload [data/new-hires.json](lab_lambda_s3_dynamodb/data/new-hires.json) at the root.
2. Return to the Lambda **Test** tab. Edit the saved event so `"key"` is `"new-hires.json"` and the bucket is unchanged; save and run it.
3. Expect `{"file": "new-hires.json", "items_written": 2}`. Refresh **Explore table items**: a fresh table now contains five items, `E1001` through `E1005`.

### Optional: see IAM deny a write

Do this only with the dedicated lab policy and role; changing a shared policy affects every identity using it.

1. In **IAM → Policies → s3-to-dynamodb-policy**, edit the JSON and remove the entire `WriteTheTable` statement. Keep the JSON valid and save the change.
2. Wait for the policy change to propagate, then run the Lambda test again. It should read the file but fail with an `AccessDeniedException` for `dynamodb:PutItem`.
3. Restore the complete policy from your edited copy of [permissions-policy.json](lab_lambda_s3_dynamodb/policies/permissions-policy.json), again replacing both placeholders. Save, wait for propagation and test again.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| `KeyError: 'TABLE_NAME'` | Add the environment variable in Lambda configuration. |
| `KeyError: 'bucket'` or `'key'` | Use those exact field names in the test event. |
| `NoSuchBucket` or `NoSuchKey` | Check the bucket name and exact, case-sensitive S3 object key. |
| `AccessDenied` for S3 | Check the execution role and the bucket name and `/*` in the policy; also check applicable bucket, encryption and organization policies. |
| `AccessDeniedException` for DynamoDB | Check the role, `dynamodb:PutItem`, and the account, Region and table name in the policy ARN. |
| `ResourceNotFoundException` | Confirm the table exists and is active in the Lambda Region, and `TABLE_NAME` matches. |
| Timeout | Confirm the timeout is 30 seconds; inspect the logs for where execution stopped. |
| Role cannot be assumed | Wait for IAM propagation and check the role's Lambda trust relationship. |
| Unable to import `lambda_function` | Confirm the file is named `lambda_function.py` and the handler is `lambda_function.lambda_handler`. |

## Clean up

These actions permanently delete data. Verify each resource is the one you created for this lab before deleting it.

1. In **Lambda → Functions**, delete `s3-to-dynamodb`.
2. In **CloudWatch → Logs → Log groups**, delete `/aws/lambda/s3-to-dynamodb` if it was created.
3. In **IAM → Roles**, delete `s3-to-dynamodb-role`. Then in **IAM → Policies**, delete `s3-to-dynamodb-policy`; detach it first if the console requires it.
4. In **S3**, empty the lab bucket, including any object versions if versioning was enabled, then delete the bucket. Do not empty a bucket containing data you need.
5. In **DynamoDB → Tables**, delete the lab's `Employees` table, including its items. Check any separately created backups or other billable resources and remove only those you no longer need.

Confirm the resources are gone from the correct account and Region. IAM is global, while the table, function and log group are regional.
