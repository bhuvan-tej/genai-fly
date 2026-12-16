# Lab: New-employee notifications with DynamoDB Streams, SNS, and SQS

This lab extends the [S3-to-DynamoDB Lambda lab](../4_iam_lambda_s3_dynamodb/Lab_Lambda_S3_to_DynamoDB.md). When a new employee is inserted, a publisher Lambda sends one notification to Amazon SNS. SNS delivers a copy to an HR inbox and another to an SQS queue for IT. An optional worker Lambda consumes the queued tasks.

This guide uses the AWS Management Console. For equivalent macOS (zsh) and Windows (PowerShell) commands, see the [lab README](README.md). Run those commands from this lab directory if using the repository checkout, and set `BUCKET` to your actual bucket name.

## What you will build

```text
S3: week2-hires.json
  -> s3-to-dynamodb (manually invoked)
  -> DynamoDB: Employees
  -> DynamoDB Streams: INSERT with NewImage
  -> Lambda: new-employee-publisher
  -> SNS: new-employee
       -> HR email subscription
       -> SQS: it-onboarding -> Lambda: it-onboarding-worker (optional)
```

| Resource | Lab configuration |
| --- | --- |
| Region | US East (N. Virginia), `us-east-1` |
| Existing DynamoDB table | `Employees`, partition key `emp_id` (String) |
| Stream view | **New image** (`NEW_IMAGE`) |
| SNS topic | `new-employee` (Standard) |
| SQS queue | `it-onboarding` (Standard) |
| Publisher Lambda | `new-employee-publisher`, Python 3.14 |
| Publisher IAM policy and role | `new-employee-publisher-policy`, `new-employee-publisher-role` |
| Optional worker Lambda | `it-onboarding-worker`, Python 3.14 |
| Worker IAM policy and role | `it-onboarding-worker-policy`, `it-onboarding-worker-role` |

## How the code and permissions fit together

The [publisher](publisher/lambda_function.py) processes a batch of stream records. It skips `MODIFY` and `REMOVE`, reads `emp_id`, `name`, `department`, and `city` from each `INSERT` record's `NewImage`, and publishes those fields as JSON to `TOPIC_ARN`. DynamoDB represents a string as `{"S": "value"}`; the helper returns an empty string if a field is missing so that a missing value doesn't stall the batch.

The [worker](worker/lambda_function.py) reads each SQS message body, unwraps the SNS `Message` field, and logs a laptop preparation task. It doesn't submit a real order. Lambda deletes the batch from SQS after a successful invocation. If the invocation fails, the messages become visible again after the visibility timeout.

| File | Purpose |
| --- | --- |
| [Publisher permissions](policies/publisher-policy.json) | Read the `Employees` stream, publish to `new-employee`, and write CloudWatch logs. |
| [Worker permissions](policies/worker-policy.json) | Receive and delete messages, read queue attributes, and write CloudWatch logs. |
| [Lambda trust policy](policies/trust-policy.json) | Allow the Lambda service to assume the execution roles. The console sets this when you select the Lambda use case. |
| [Queue access policy](policies/queue-policy.json) | Allow `sns.amazonaws.com` to send to `it-onboarding` only when the source ARN matches `new-employee`. This policy belongs to the queue, not a Lambda role. |
| [CLI queue attributes](policies/queue-attributes.json) | Provide the queue policy in the format expected by `aws sqs set-queue-attributes`. |

## Before you start

- Keep the previous lab's `Employees` table, S3 bucket, and `s3-to-dynamodb` function. Use the same AWS account and Region throughout.
- Use an email address you can access now; SNS won't deliver email notifications until you confirm the subscription.
- Use sample data and resources dedicated to the lab. AWS usage can incur charges, so clean up when finished.

## Console walkthrough

### Step 0: Check the previous lab

Select **US East (N. Virginia)** (`us-east-1`). Verify that `Employees`, the lab bucket, and `s3-to-dynamodb` still exist. You should have `E1001` through `E1003`, plus `E1004` and `E1005` if you loaded the second file in the previous lab. If you already cleaned up, repeat [steps 0 through 6 of that lab](../4_iam_lambda_s3_dynamodb/Lab_Lambda_S3_to_DynamoDB.md#0-choose-your-account-region-and-bucket-name).

### Step 1: Turn on DynamoDB Streams

Open **DynamoDB > Tables > Employees > Exports and streams**. Under **DynamoDB stream details**, choose **Turn on** and select **New image** so the publisher receives the item's attributes after a write. Save the change and confirm the stream has an ARN. Turning on the stream does not generate records for items already in the table.

### Step 2: Create the SNS topic

Open **SNS > Topics > Create topic**. Choose **Standard**, name the topic `new-employee`, and create it. Copy the topic ARN for the publisher.

### Step 3: Confirm the email subscription

On the topic page, choose **Create subscription**. Select **Email**, use your email address as the endpoint, and create the subscription. Open the SNS confirmation email and choose **Confirm subscription**. Check in SNS that the subscription is confirmed before proceeding.

### Step 4: Connect the SQS queue

1. In **SQS**, create a **Standard** queue named `it-onboarding` with the default settings.
2. Open the queue and choose **Subscribe to Amazon SNS topic**. Select `new-employee` and save.
3. Check that the topic lists the email and SQS subscriptions. In the queue's **Access policy**, verify that SNS can call `sqs:SendMessage` and that `aws:SourceArn` is restricted to your topic. Leave **Raw message delivery** off to inspect the SNS envelope in Step 8.

### Step 5: Create the publisher execution role

1. Copy the [publisher policy](policies/publisher-policy.json) and replace every `ACCOUNT_ID` placeholder with your 12-digit AWS account ID.
2. In **IAM > Policies > Create policy**, paste the edited policy into the **JSON** editor and save it as `new-employee-publisher-policy`.
3. In **IAM > Roles > Create role**, choose **AWS service > Lambda**. Attach the custom policy and name the role `new-employee-publisher-role`.

### Step 6: Deploy the publisher Lambda

1. In **Lambda**, create `new-employee-publisher` from scratch with **Python 3.14** and the existing execution role `new-employee-publisher-role`.
2. Paste [the publisher code](publisher/lambda_function.py) into `lambda_function.py` and deploy. Use `lambda_function.lambda_handler` as the handler.
3. Under **Configuration > Environment variables**, set `TOPIC_ARN` to the SNS topic ARN from Step 2.
4. Choose **Add trigger**, select **DynamoDB**, and choose the `Employees` stream. Set batch size to `10` and starting position to **Latest**.
5. Wait until the mapping is **Enabled** before inserting new employees. With **Latest**, writes made during setup might not be picked up.

### Step 7: Load the new hires

Upload [week2-hires.json](data/week2-hires.json) to the root of your lab S3 bucket. Then open the **Test** tab of the existing `s3-to-dynamodb` function and invoke it with this event, replacing `YOUR_BUCKET_NAME`:

```json
{
  "bucket": "YOUR_BUCKET_NAME",
  "key": "week2-hires.json"
}
```

Expect `{"file": "week2-hires.json", "items_written": 2}`. If the employee IDs are new, the two inserts (`E1006`, Arjun, and `E1007`, Divya) start the notification flow. Uploading the file alone does not run the loader, and you do not manually invoke the publisher.

### Step 8: Verify delivery

| Where to check | Expected result |
| --- | --- |
| Confirmed inbox | `New employee: Arjun` and `New employee: Divya` |
| SQS > `it-onboarding` > Send and receive messages | Poll to see the queued notifications. The body is an SNS JSON envelope; `Message` contains the employee JSON as a string. |
| Lambda > `new-employee-publisher` > Monitor > View CloudWatch logs | `Published E1006 Arjun` and `Published E1007 Divya` |

Polling the queue does not delete messages. With the default 30-second visibility timeout, received messages become available again after 30 seconds if no consumer deletes them. The stream and queue can deliver records more than once, so treat two notifications as the expected clean-run result, not an exactly-once guarantee.

### Step 9 (optional): Process the queue with a worker Lambda

1. Replace `ACCOUNT_ID` in a copy of the [worker policy](policies/worker-policy.json), then create it in IAM as `it-onboarding-worker-policy`.
2. Create the Lambda execution role `it-onboarding-worker-role` and attach the worker policy.
3. In Lambda, create `it-onboarding-worker` with **Python 3.14** and the worker role. Deploy [the worker code](worker/lambda_function.py) with handler `lambda_function.lambda_handler`.
4. Add an **SQS** trigger for `it-onboarding` with a batch size of `10`.
5. Check CloudWatch for `IT task: prepare a laptop for Arjun (E1006, Finance, Kolkata)` and the corresponding log for Divya. Once Lambda processes the messages successfully, the queue drains. If you just polled the queue, wait for any hidden messages to become visible again.

### Try these

| Experiment | What it shows |
| --- | --- |
| Run `s3-to-dynamodb` again with the same file and unchanged items. | An identical write doesn't create a stream change record or a new notification. |
| Update `E1006` in DynamoDB by changing `city` to `Mumbai`. | The publisher logs `Skipping MODIFY`; there is no new notification. |
| Create a new table item with `emp_id` `E1008` and String values for `name`, `department`, and `city`. | A direct insert produces the same email and queue message as an insert from the S3 loader. |
| Remove your SNS email subscription, then insert another new item, such as `E1009`. | The SQS subscription still receives the notification. |

### Step 10: Clean up

Delete only resources created for this lab. Skip the worker resources if you didn't build them.

1. Remove the event source mappings from `new-employee-publisher` and `it-onboarding-worker`, then delete the functions.
2. In CloudWatch, delete `/aws/lambda/new-employee-publisher` and `/aws/lambda/it-onboarding-worker` if they exist.
3. In IAM, delete the lab execution roles, then delete their custom policies.
4. Delete the `new-employee` SNS topic and the `it-onboarding` SQS queue.
5. Turn off the `Employees` stream if you enabled it for this lab and no other consumers use it.
6. If you're finished with the earlier lab too, use its [cleanup steps](../4_iam_lambda_s3_dynamodb/Lab_Lambda_S3_to_DynamoDB.md#clean-up) for the original function, bucket, and table.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| The publisher has no logs. | Verify that the stream is on, the mapping is enabled, and you inserted an ID that wasn't already in the table. |
| Lambda can't add the DynamoDB trigger. | Verify the publisher role's stream permissions and the account ID in the policy. |
| The publisher logs `KeyError: 'TOPIC_ARN'` or an SNS authorization error. | Set `TOPIC_ARN` and check that the execution role allows `sns:Publish` to that exact ARN. |
| No email arrives. | Confirm the email subscription, check spam, and look for a successful publisher invocation. |
| Email arrives but the queue stays empty. | Check the SQS subscription, the queue's SNS access policy, and whether the worker already consumed the messages. |
| Lambda can't add the SQS trigger. | Check that the worker's execution role allows `sqs:ReceiveMessage`, `sqs:DeleteMessage`, and `sqs:GetQueueAttributes` on the correct queue. |
| Messages reappear after being received. | A manual poll doesn't delete messages. If the worker is enabled, check its CloudWatch logs for an exception. |
| Existing employees never produced notifications. | The stream is a change log, not a backfill, and the publisher handles only `INSERT` records. |

## Key takeaways

DynamoDB Streams records changes, the publisher decides which changes matter, SNS fans out the notification, and SQS buffers work independently of the email subscriber. A failed stream batch can hold up later records in its shard, and a failed SQS batch can be delivered again. In production, make processing idempotent and configure failure handling for both consumers.
