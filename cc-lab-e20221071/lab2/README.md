# Cloud Lab 2 Submission — Load Balancer and Auto Scaling

- **Student name:** **Din Rasy**
- **Student ID:** **e20221071**
- **Learner Lab user name:** **voclabs/user5571528=DIN_RASY**
- **Date completed:** **2026-11-20**

---

## Security groups

![LoadBalancerSecurityGroup](images/01-sg-load-balancer.png)

![LaunchTemplateSecurityGroup](images/02-sg-launch-template.png)

## Target group

![LoadBalancerTargetGroup](images/03-target-group.png)

![Health checks](images/04-health-checks.png)

## Application Load Balancer

![Load balancer list](images/05-load-balancer-list.png)

![Load balancer details](images/06-load-balancer-details.png)

## Launch template

![AutoScalingLaunchTemplate](images/07-launch-template.png)

## Auto Scaling group

![Auto Scaling groups](images/08-asg-list.png)

![Auto Scaling group details](images/09-asg-details.png)

## Load balancing test

![First request](images/10-browser-1.png)

![Second request, different host](images/11-browser-2.png)

## Simulated application failure

![Stopping httpd](images/12-stop-httpd.png)

![Target unhealthy or draining](images/13-target-unhealthy.png)

![New target healthy](images/14-target-replaced.png)

About how many minutes passed between stopping `httpd` and the new instance becoming healthy?

About **6 minutes** passed between stopping `httpd` (~11:32) and the replacement instance (`i-052473e149c27b2b3`) launching (~11:34), finishing its user-data installation, and becoming healthy (~11:38).

---

## Questions

1. **Why does the page show a different host name when you refresh it?**
   The Application Load Balancer distributes incoming HTTP requests across the healthy EC2 instances registered in `LoadBalancerTargetGroup` using a routing algorithm (round-robin by default). Each EC2 instance serves an `index.html` file containing its own private hostname (`$(hostname)`), so refreshing the browser routes subsequent requests to different backend instances and displays their respective hostnames.

2. **After you stopped `httpd`, the instance was still *running* in EC2, but the target group marked it *unhealthy*. What did the health check test, and why did the instance fail it?**
   The target group health check sends HTTP `GET` requests to path `/` on port `80` every 30 seconds and expects an HTTP `200 OK` response. Although the underlying EC2 virtual machine was still running, stopping `httpd.service` shut down the Apache web server listening on port 80, causing connection attempts to be refused and failing two consecutive health checks.

3. **Who replaced the failed instance: the load balancer, the target group, or the Auto Scaling group? Explain the role of each one.**
   - **Auto Scaling group (`MyAutoScalingGroup`):** Replaced the failed instance. Because Elastic Load Balancing health checks were enabled, the ASG detected that a target was marked unhealthy, terminated the failed instance, and launched a new instance from `AutoScalingLaunchTemplate` to maintain the desired capacity of 2.
   - **Target group (`LoadBalancerTargetGroup`):** Monitored the health of registered targets on port 80, marked the unresponsive instance as *unhealthy*, and drained/deregistered it so traffic would no longer be sent to it.
   - **Load balancer (`MyLoadBalancer`):** Acted as the single entry point for client requests, evaluated its HTTP:80 listener rule, and routed incoming traffic only to targets marked *healthy* in the target group.

4. **With desired 2, minimum 2 and maximum 3, how many instances run normally? In what situation could there be 3?**
   Normally, **2 instances** run to match the desired capacity. There could be **3 instances** if a scaling policy (such as a target tracking policy triggered by high CPU utilization or high request count per target) scales the group out during a traffic spike, or if a user manually increases the desired capacity to 3.

5. **The instances' security group allows HTTP from anywhere. How could you change it so that the instances accept HTTP **only** from the load balancer?**
   Edit the inbound rules of `LaunchTemplateSecurityGroup` and change the **Source** of the **HTTP (port 80)** rule from `0.0.0.0/0` (Anywhere-IPv4) to the security group ID of the load balancer (`LoadBalancerSecurityGroup`). This ensures instances only accept web traffic forwarded through `MyLoadBalancer` rather than direct internet requests.

## Problems and how I solved them (optional)

- **Recreating the environment for the failure simulation:** After completing screenshots 01–11 earlier and cleaning up the initial resources, I rebuilt the security groups, target group, Application Load Balancer, launch template, and Auto Scaling group with the exact lab resource names so I could run the `httpd` stop test and capture screenshots 12–14 cleanly.

## AI note (optional)

- **Suggestion and verification:** An AI assistant suggested running `sudo systemctl stop httpd.service` via EC2 Instance Connect to simulate an application-level failure without stopping the EC2 instance itself, and waiting for two 30-second health check intervals before checking the target status. I verified this in the AWS Console by observing the instance remain in the *Running* state on the EC2 Instances page while transitioning to *Unhealthy* and *Draining* in `LoadBalancerTargetGroup`, followed by `MyAutoScalingGroup` launching a replacement instance that turned *Healthy*.

## Clean up

- [x] `MyAutoScalingGroup` deleted and its instances terminated.
- [x] `AutoScalingLaunchTemplate` deleted.
- [x] `MyLoadBalancer` and `LoadBalancerTargetGroup` deleted.
- [x] Both security groups deleted.