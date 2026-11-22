# Cloud Lab 3 Challenge Submission — Secure S3 Bucket

Copy this template to `cc-lab-YOUR_ID/lab3-challenge/README.md` in your own repository. Follow [the challenge](lab3-challenge.md). Put your screenshots in `lab3-challenge/images/` and your policy in `lab3-challenge/bucket-policy.json`.

- **Student name:** Din Rasy
- **Student ID:** e20221071
- **Learner Lab user name:** voclabs/user5571528=DIN_RASY
- **Bucket name:** clab-datastore-195513383627
- **Date completed:** 2026-11-22

---

## 1. Bucket

![Bucket list](images/01-bucket.png)

## 2. Object ownership

![Object Ownership](images/02-object-ownership.png)

## 3. Public access policy

![Bucket policy](images/03a-bucket-policy.png)

![Public object loaded in the browser](images/03b-public-object.png)

![Private object denied](images/03c-private-object.png)

My policy is in [bucket-policy.json](bucket-policy.json). Explain which line limits public access to the `public/` folder:

- The `"Resource": "arn:aws:s3:::clab-datastore-195513383627/public/*"` line restricts the `s3:GetObject` permission exclusively to objects whose key starts with the `public/` prefix, keeping objects at the bucket root and in any other prefix private.

## 4. Versioning

![Versioning enabled](images/04-versioning.png)

## 5. Lifecycle rule

![Lifecycle rule](images/05-lifecycle.png)

---

## Questions

1. **You turned off parts of *Block Public Access* for this bucket. Why was that needed, and why is it still safe for the objects outside `public/`?**
   - Amazon S3's *Block Public Access* acts as an account/bucket-level guardrail that overrides and blocks any bucket policy granting public permissions (`"Principal": "*"`), so disabling the two public-bucket-policy block settings was required before S3 would allow saving or enforcing the policy. Objects outside `public/` remain safe because S3 denies all public access by default unless explicitly allowed, the two ACL public-block settings remain enabled, and the bucket policy's `Resource` ARN matches only `arn:aws:s3:::clab-datastore-195513383627/public/*`.

2. **What is a *noncurrent version*? Give an example from your own test.**
   - When bucket versioning is enabled and an existing object is overwritten or deleted, S3 retains the previous copy instead of permanently removing it; that superseded copy becomes a **noncurrent version**, while the newly uploaded copy becomes the **current version**. For example, after uploading an updated `public/index.html`, toggling **Show versions** in the bucket showed the newly uploaded `index.html` as the current version and the earlier `index.html` with its own unique Version ID as a noncurrent version.

3. **Why move noncurrent versions to S3 Standard-IA instead of deleting them?**
   - Transitioning noncurrent versions to **S3 Standard-IA (Infrequent Access)** reduces storage costs for older revisions that are rarely accessed, while still keeping them immediately recoverable if the content team needs to roll back an accidental overwrite or audit past travel offers.

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

- **Suggestion:** The AI assistant suggested unchecking only the two *bucket policy* options under **Block Public Access** (leaving the two *ACL* block options enabled) and scoping the bucket policy `Resource` to `"arn:aws:s3:::clab-datastore-195513383627/public/*"`.
- **Verification:** I tested both object URLs directly in the browser—confirming `https://clab-datastore-195513383627.s3.us-east-1.amazonaws.com/public/index.html` loaded publicly while `https://clab-datastore-195513383627.s3.us-east-1.amazonaws.com/secret.txt` at the bucket root returned `AccessDenied`.

## Clean up

- [x] All object versions deleted and the bucket deleted.