# Cloud Lab 5 Submission — AWS Database Lab

- **Student name:** Din Rasy
- **Student ID:** e20221071
- **Learner Lab user name:** voclabs/user5571528=DIN_RASY
- **Date completed:** November 24, 2026

---

## 1. Security Group Rules

`aws-database-options-security-group` with its inbound rules (SSH port 22, Custom TCP ports 8000 and 5173) and its outbound rule.

![Security group rules](images/01-security-group.png)

## 2. EC2 Instance Running

`aws-database-options-lab-instance` in the **Running** state with `aws-database-options-security-group` attached.

![EC2 instance running](images/02-ec2-running.png)

## 3. S3 Bucket

Your `clab-imagestore-dinrasy` bucket with its public access settings and bucket policy visible.

![S3 bucket permissions](images/03-s3-bucket.png)

## 4. RDS DB Instance

`aws-dbo-sql` with the status **Available** and its endpoint visible.

![RDS DB instance](images/04-rds-sql.png)

## 5. Aurora DB Status

The `aws-dbo-aurora` cluster with the status **Available** and its writer and reader endpoints visible.

![Aurora DB status](images/05-aurora-cluster.png)

## 6. DynamoDB Table

The `posts` table with the status **Active** and its partition key `post_id` visible.

![DynamoDB table](images/06-dynamodb-table.png)

## 7. Application Configuration and Testing

The EC2 instance terminal after `npm start`, showing that the application started.

![Application started in the terminal](images/07-app-start.png)

The application running in your browser at `http://3.90.113.144:5173`, with the address bar visible.

![Application in the browser](images/08-app-browser.png)

## 8. Final Infrastructure

One collage of the resources you created: EC2 instance, security group, RDS and Aurora databases, DynamoDB table and S3 bucket.

![Final infrastructure](images/09-final-infrastructure.png)

## Signup and Sample Post (optional)

The signup or login page and a sample post. *(Delete this section if you did not take this screenshot.)*

![Signup and sample post](images/10-signup-post.png)

## Errors and troubleshooting (optional)

- **Error 1 — `ERR_CONNECTION_TIMED_OUT` when opening the RDS endpoint in a browser:**
  - *Cause:* Amazon RDS endpoints accept MySQL protocol connections on port `3306` inside the VPC rather than HTTP/HTTPS requests from a public web browser.
  - *Resolution:* Connected to the RDS and Aurora endpoints from inside `aws-database-options-lab-instance` using the `mysql` CLI via EC2 Instance Connect, and accessed the Vite web frontend via `http://3.90.113.144:5173`.
- **Error 2 — `address already in use` on port `8000` / "Sign up failed" in the browser:**
  - *Cause:* Running `npm start` while a previous FastAPI/Vite process was still bound to ports `8000` and `5173` caused a port conflict, and an initial configuration mismatch prevented `/signup` from completing.
  - *Resolution:* Stopped stale background processes (`pkill -f fastapi` and `pkill -f vite`), verified the `users` table and Aurora credentials in `/DatabaseOptions/backend.py` and `baseURL` (`http://3.90.113.144:8000`) in `/DatabaseOptions/socialmedia/src/Pages/axiosConfig.js`, and restarted cleanly with `npm start`.

---

## Questions

1. **Signup writes to the Aurora writer endpoint and login reads from the reader endpoint. Your cluster has no Aurora Replica. Which instance answers the reader endpoint, and why does the application still work?**
   - The primary **writer instance** (`aws-dbo-aurora-instance-1`) answers the reader endpoint. In Amazon Aurora, the cluster's reader endpoint load-balances read connections across available Aurora Replicas, and when no read replicas exist in the cluster, Aurora automatically routes reader endpoint traffic to the primary writer instance. Because the writer instance handles both read and write queries seamlessly, `/login` continues to work without error.

2. **A post is split between the `user_post` table in RDS and the `posts` table in DynamoDB. What does each one store, and how does `/get_posts` join them?**
   - **RDS (`user_post` table):** Stores the relational mapping between the post and its author—specifically `id` (the primary key formed from `username + timestamp`) and `username`.
   - **DynamoDB (`posts` table):** Stores the post's flexible content attributes—specifically `post_id` (partition key), `title`, `content`, and optionally `media` (the public S3 URL if an image was attached).
   - **How `/get_posts` joins them:** The endpoint runs `SELECT id, username FROM user_post` against the MySQL RDS database to fetch all post IDs and usernames, iterates over each row, performs a `table.get_item(Key={'post_id': post_id})` lookup in DynamoDB to retrieve `title`, `content`, and `media`, attaches the `username` from RDS to the DynamoDB item dictionary, and returns the combined list.

3. **The post ID is the username followed by the time (`%H:%M:%S`). What happens if the same user publishes two posts in the same second, or on two different days at the same time?**
   - Because `datetime.now().strftime('%H:%M:%S')` only records hours, minutes, and seconds (with no date or sub-second precision), both scenarios produce the exact same `id` string (e.g., `rasy21:15:30`). When `/create_post` attempts to insert that duplicate `id` into the `user_post` table in RDS—where `id` is defined as `PRIMARY KEY`—MySQL rejects the `INSERT` with a duplicate-key (`IntegrityError`) exception, causing the request to fail with HTTP `500` ("Error creating Post") and preventing the second post from being saved.

4. **Why does the post content go into DynamoDB instead of a SQL table, according to the lab's database design?**
   - According to the lab's database design, post details are stored in DynamoDB because the structure and fields of posts can vary from post to post—for example, some posts include an optional `media` URL while others omit it. DynamoDB's schemaless NoSQL item model handles varying attributes per item without requiring `NULL` columns or schema migrations, while providing fast key-value lookups by `post_id`.

5. **The `users` table stores the password exactly as the user typed it, and the S3 bucket allows anyone to read its objects. Name one risk of each choice.**
   - **Plain-text passwords in `users`:** If an attacker gains read access to the database, backups, or query logs (via SQL injection or compromised credentials), every user's password is immediately exposed without needing to crack a cryptographic hash (such as bcrypt or Argon2), also enabling credential-stuffing attacks on other services where users reuse passwords.
   - **Public `s3:GetObject` bucket policy:** Anyone on the internet who discovers or guesses an object key/URL (or enumerates predictable `posts/<username><HH:MM:SS>/<filename>` paths) can freely download and view uploaded media files without authentication, potentially exposing private user images and incurring unauthorized S3 data-transfer bandwidth costs.

## Clean up

- [x] EC2 instance terminated and `aws-database-options-security-group` deleted.
- [x] RDS instance `aws-dbo-sql` and Aurora cluster `aws-dbo-aurora` deleted.
- [x] S3 bucket emptied and deleted.
- [x] DynamoDB table `posts` deleted.