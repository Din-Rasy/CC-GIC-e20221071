# Cloud Lab 3 Submission — AWS Storage Options

Copy this template to `cc-lab-YOUR_ID/lab3/README.md` in your own repository. Follow [the instructions](lab3-instruction.md). Put your screenshots in `lab3/images/` with the file names below.

- **Student name:** **Din Rasy**
- **Student ID:** **e20221071**
- **Learner Lab user name:** **voclabs/user5571528=DIN_RASY**
- **Date completed:** **2026-11-22**

---

## Part 2.1 — Amazon S3

### Bucket list

![S3 bucket list](images/01-s3-bucket-list.png)

### Uploaded files

![Objects in the bucket](images/02-s3-objects.png)

### Static website

![Static website in the browser](images/03-s3-website.png)

---

## Part 2.2 — Amazon EBS

### Volumes page

![Backup Volume in use](images/04-ebs-volumes.png)

### Attached volume (`lsblk`)

![lsblk output](images/05-ebs-lsblk.png)

Which device name did your volume get (`xvdf`, `nvme1n1`, ...)?

**`nvme1n1`** (shown as `/dev/nvme1n1` because `t3.medium` instances expose EBS volumes as NVMe block devices).

### File read on instance-2

![testfile.txt on instance-2](images/06-ebs-second-instance.png)

---

## Part 2.3 — Amazon EFS

### File system and mount targets

![clab-efs and its mount targets](images/07-efs-file-system.png)

### File created on instance-1

![Writing the file on instance-1](images/08-efs-write.png)

### File listed on instance-3

![Reading the file on instance-3](images/09-efs-read.png)

---

## Questions

1. **After you turned on static website hosting, the endpoint first answered *403 Forbidden*. Why, and what changed after you added the bucket policy?**
   - By default, Amazon S3 blocks public access and keeps all buckets and objects private, so enabling static website hosting without granting read permissions causes anonymous HTTP visitors to receive `403 Forbidden`. Adding the bucket policy explicitly granted `s3:GetObject` to `Principal: "*"` on `arn:aws:s3:::static-web-bucket-195513383627/*`, allowing public read access to every file in the bucket over the static website endpoint.

2. **`testfile.txt` was still there after you moved *Backup Volume* to `instance-2`. What would have happened to a file saved on `instance-1`'s *root* volume after terminating `instance-1`?**
   - Any file saved on `instance-1`'s root EBS volume would have been permanently deleted. Root volumes created with an EC2 instance have `DeleteOnTermination` enabled by default, whereas separate attached EBS data volumes (`Backup Volume`) have `DeleteOnTermination` disabled and persist independently of the instance lifecycle.

3. **Why did you run `mkfs` on `instance-1` but not on `instance-2`?**
   - `mkfs -t ext4` initializes a brand-new, empty `ext4` file system on an unformatted raw block device. Running `mkfs` a second time on `instance-2` would overwrite the partition metadata and erase `testfile.txt`; since the volume already contained a valid `ext4` file system, `instance-2` only needed to mount it with `mount`.

4. **Why could `instance-1` and `instance-3` use the EFS file system at the same time, when an EBS volume had to be detached first? Why did they have to be in the subnets of the mount targets?**
   - Amazon EFS is a managed network file system (NFSv4) designed for concurrent multi-instance read/write access across multiple Availability Zones, whereas a standard EBS volume is a single-attach block device bound to one EC2 instance within a single AZ at a time. EC2 instances must reside in subnets (and AZs) that have EFS mount targets—with NFS port `2049` open—because each mount target provisions a private Elastic Network Interface (ENI) IP endpoint in that subnet for instances to connect over NFS.

5. **For each need, choose S3, EBS or EFS and give one reason: (a) a website's images, (b) the disk of a database server, (c) a folder shared by several web servers.**
   - **(a) A website's images — Amazon S3:** Object storage serves static assets directly over HTTP/HTTPS with high durability, unlimited scalability, and low storage cost without needing to manage a file system or server.
   - **(b) The disk of a database server — Amazon EBS:** Databases require low-latency, high-IOPS persistent block-level storage attached directly to a single compute instance for fast transactional reads and writes.
   - **(c) A folder shared by several web servers — Amazon EFS:** EFS provides a shared POSIX-compliant network file system that multiple EC2 instances across different Availability Zones can mount and access concurrently.

## Problems and how I solved them (optional)

1. **EC2 Instance Connect username mismatch:** Connecting with the default `ec2-user` failed because the lab instances run Ubuntu Server 24.04 LTS. I resolved this by changing the EC2 Instance Connect **User name** to `ubuntu`.
2. **Disk full during `amazon-efs-utils` compilation on `instance-1`:** Compiling Rust and building `amazon-efs-utils` from source filled the 8 GiB root volume on `instance-1` (`No space left on device`), preventing `amazon-efs-utils` from unpacking while `nfs-common` had already installed. I cleared `~/.cargo`, `~/.rustup`, and the Rust `target/` build directory, ran `apt-get -f -y install` to finish configuring `nfs-common`, and mounted `clab-efs` directly using standard NFSv4 (`mount -t nfs4 -o nfsvers=4.1 ... fs-04130821b0041091f.efs.us-east-1.amazonaws.com:/ /home/ubuntu/efsmount`).

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

- **Suggestion:** When `amazon-efs-utils` failed to unpack on `instance-1` due to insufficient disk space from the Rust toolchain, the AI assistant suggested removing `~/.cargo`, `~/.rustup`, and the `target/` build folder, finishing `apt-get -f -y install` for `nfs-common`, and mounting EFS directly via `mount -t nfs4` using the file system's regional DNS endpoint (`fs-04130821b0041091f.efs.us-east-1.amazonaws.com:/`).
- **Verification:** I checked the mount with `df -h | grep efsmount` (confirming `fs-04130821b0041091f.efs.us-east-1.amazonaws.com:/` was mounted at `/home/ubuntu/efsmount`), wrote `file_from_1.txt` on `instance-1` (`us-east-1a`), and verified from `instance-3` (`us-east-1b`) via `ls` and `cat file_from_1.txt` that the file immediately appeared across Availability Zones.

## Clean up

- [x] Instances `instance-1`, `instance-2`, `instance-3` terminated.
- [x] `clab-efs` and **Backup Volume** deleted.
- [x] Security groups `efs-sg` and `ec2instances-sg` deleted.
- [x] S3 bucket emptied and deleted.