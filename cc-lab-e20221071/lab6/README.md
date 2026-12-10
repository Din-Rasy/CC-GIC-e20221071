# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** Din Rasy
- **Student ID:** e20221071
- **Learner Lab user name:** voclabs/user5571528=DIN_RASY
- **Bucket name:** my-bucket-195513383627
- **Date completed:** December 10, 2026

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

I uploaded three `.png` image files (`image3.png`, `image4.png`, and `image5.png`) one at a time to the root of `my-bucket-195513383627`. The Lambda function automatically extracted the `.png` file extension, created the `png/` folder prefix, moved all three files into `png/`, and deleted the original copies from the root of the bucket.

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. **Describe, step by step, what happens from the moment you click Upload until the log line appears in CloudWatch. Name each AWS service involved.**
   - **Amazon S3:** When I click **Upload**, the file is stored in the S3 bucket (`my-bucket-195513383627`), which generates an `s3:ObjectCreated:Put` event.
   - **S3 Event Notification / Trigger:** S3 detects the `PUT` event matching the configured trigger and asynchronously invokes the target function (`educative-lambda-function`), passing the bucket name and object key in the JSON event payload.
   - **AWS IAM:** Before executing, AWS Lambda assumes the `LabRole` execution role to obtain temporary credentials with permissions to read/write S3 objects and write logs.
   - **AWS Lambda:** Lambda provisions an execution environment, runs `lambda_handler`, extracts the file extension, calls `s3.copy_object` to place the file into the `<extension>/` folder, calls `s3.delete_object` to remove the original file from the root, lists all folders to count the files of each type, and executes `print(...)`.
   - **Amazon CloudWatch Logs:** Lambda automatically captures standard output (`stdout`) from the `print` statement and streams the log message (`We have 3 png file(s).`) along with `START`, `END`, and `REPORT` events to the `/aws/lambda/educative-lambda-function` log group.

2. **Why was the trigger limited to PUT events? What would happen with All object create events?**
   - Uploading a file from the console/client is a `PUT` event, whereas the Lambda function's `s3.copy_object()` call generates a `Copy` (`s3:ObjectCreated:Copy`) event in the same bucket. Limiting the trigger to **PUT** ensures that only user uploads invoke the function and that the function's own copy operation does not re-trigger itself.
   - If **All object create events** were selected, `s3.copy_object()` would immediately trigger a second Lambda invocation on the copied file (`png/image3.png`). In this specific code, the second run would attempt to copy `png/image3.png` onto itself (`png/image3.png`), which S3 rejects with an error, causing Lambda to retry the failed event; if the code generated a new key on each run, it would cause an infinite recursive invocation loop.

3. **The function uses `LabRole`. Which two permissions does this role need for the function to work?**
   1. **Amazon S3 permissions** (`s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`, and `s3:ListBucket`) to read the uploaded object, copy it into the extension folder, delete the original object, and list objects to count files per folder.
   2. **Amazon CloudWatch Logs permissions** (`logs:CreateLogGroup`, `logs:CreateLogStream`, and `logs:PutLogEvents`) to create the function's log stream and write `print()` output and execution reports to CloudWatch Logs.

4. **You never started or stopped a server in this lab. Who runs your code, and what do you pay for?**
   - **AWS Lambda** (managed by AWS) provisions, scales, patches, and manages the underlying compute infrastructure and runtime environment automatically whenever an event arrives.
   - Under the serverless pay-as-you-go model, you only pay for the **number of requests** (invocations) and the **compute duration** (execution time in milliseconds multiplied by the amount of memory allocated to the function)—you pay nothing when the function is idle.

## Problems and how I solved them (optional)

- **Global S3 Bucket Name Conflict:** When initially attempting to create `my-bucket-195513383627` in the S3 Global namespace, AWS reported *"Bucket with the same name already exists"* because S3 bucket names are shared globally across all AWS accounts and Learner Lab sandbox IDs are reused across sessions. After verifying no active buckets existed in my account and retrying once the global name cleared, the bucket was successfully created in `us-east-1`.

## AI note (optional)

- An AI assistant helped guide the Lambda console configuration (locating **Custom execution role → `LabRole`** under **Additional settings** in the updated Lambda UI) and verified why restricting the S3 trigger to `PUT` prevents recursive `Copy` triggers. I verified both by testing sequential `.png` uploads in S3 and confirming single, error-free executions in CloudWatch Logs.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.