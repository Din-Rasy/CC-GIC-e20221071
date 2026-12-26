# Cloud Lab 8 Submission — Cost Estimation

- **Student name:** Din Rasy
- **Student ID:** e20221071
- **Date completed:** December 26, 2026
- **Public estimate link:** https://calculator.aws/#/estimate?id=fe41f3ef8c88ab8ac4a0e060760270a56c7860eb
- **CSV export:** [estimate.csv](estimate.csv)

---

## 1. Services added

![My Estimate with three services](images/01-services-added.png)

## 2. Load balancer configuration

![Elastic Load Balancing configuration](images/02-load-balancer.png)

## 3. EC2 configuration

![EC2 configuration](images/03-ec2.png)

## 4. Cost summary

![Estimate summary](images/04-summary.png)

| Service | Monthly cost (USD) | 12-month cost (USD) |
|---|---:|---:|
| Elastic Load Balancing | $51.47 | $617.64 |
| Amazon EC2 | $32.19 | $386.28 |
| Amazon RDS for MySQL | $285.07 | $3,420.84 |
| **Total** | **$368.73** | **$4,424.76** |

## 5. CSV export

![CSV export](images/05-csv-export.png)

## 6. Shared link

![Share dialog](images/06-share-link.png)

---

## Questions

1. **Which service costs the most in your estimate? Give one reason from its configuration.**
   **Amazon RDS for MySQL** costs the most ($285.07/month) because it uses a **Multi-AZ** deployment with a `db.m6g.large` instance and 100 GB of `gp2` storage, which runs both a primary and a standby database instance for high availability.

2. **Change the RDS deployment from Multi-AZ to Single-AZ (do not save it in your shared estimate). How does the RDS cost change, and what do you lose by choosing Single-AZ?**
   Changing to **Single-AZ** cuts the RDS cost roughly in **half** (around **$142.54/month** instead of $285.07/month, since you only pay for one instance and one set of storage). You lose **high availability and automatic failover**—if the database instance or Availability Zone fails, the application goes down until it is manually restored.

3. **The EC2 workload uses Daily spike traffic (1 instance, 2 at peak). Why is this cheaper than running 2 instances all the time?**
   With **On-Demand** pricing, you only pay for the second `t4g.small` instance during peak hours (8 hours 30 minutes/day, Monday–Friday) rather than 24/7. During off-peak hours and weekends, only 1 instance runs, significantly reducing total compute hours.

4. **Why is it useful to estimate the cost of an architecture before deploying it?**
   It helps you budget accurately, compare configuration trade-offs (such as Multi-AZ vs. Single-AZ or instance sizing), and avoid unexpected or high monthly AWS bills after deployment.

## AI note (optional)

An AI tool reminded me to select **Amazon RDS for MySQL** instead of **RDS Custom for SQL Server** when `db.m6g.large` did not appear in the instance list. I switched to **Amazon RDS for MySQL**, verified `db.m6g.large` appeared, and confirmed the monthly estimate dropped to $285.07.