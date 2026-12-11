# AWS Console Deployment Guide

Confirm your own VPC and subnet names/IDs before following this lab. The notes use `project1-vpc`, `Public-1a`, and `Public-2b` as example names. You need two public subnets in separate AZs, an attached Internet Gateway, and a public route to it. AWS resources can incur costs while active.

## 1 — `alb-sg` (load balancer firewall)
VPC → Security groups → Create. Name `alb-sg`; description `Allow HTTP from the internet to the load balancer`; choose the project VPC. Inbound: HTTP/TCP 80 from Anywhere-IPv4 (`0.0.0.0/0`). Keep default outbound. Evidence: `screenshots/01a-alb-security-group.webp`.

## 2 — `app-sg` (instance firewall)
Create a security group in the same VPC named `app-sg`; description `Allow HTTP from the load balancer only`. Inbound: HTTP/TCP 80, Custom source, select `alb-sg`. Keep default outbound. This prevents direct web access to instances. Evidence: `screenshots/01b-app-security-group.webp`.

## 3 — Launch template `app-template`
EC2 → Launch Templates → Create. Name `app-template`, description `Web server for Project 2`; Amazon Linux (lab notes use Amazon Linux 2023); instance type `t3.micro`; no key pair unless SSH is needed; select `app-sg`; leave subnet unset for ASG placement; enable auto-assign public IPv4 if using public subnets for package installation; default storage. Under Advanced details → User data, paste [`../scripts/user-data.sh`](../scripts/user-data.sh). Create. Evidence: `02-launch-template.webp` and `02b-user-data.png`.

## 4 — Target group `app-tg`
EC2 → Target Groups → Create. Target type Instances; name `app-tg`; HTTP port 80; IPv4; project VPC; HTTP1. Health check HTTP path `/`. Advanced settings: healthy threshold 2, unhealthy threshold 2, timeout 5 seconds, interval 10 seconds, success code 200. Do not manually register targets; ASG registers them. Evidence: `03-target-group.webp`, `03b-health-checks.webp`.

## 5 — Application Load Balancer `app-alb`
EC2 → Load Balancers → Create → Application Load Balancer. Name `app-alb`; Internet-facing; IPv4; project VPC; select two public subnets in different AZs (lab uses `ap-southeast-2a` and `ap-southeast-2b`). Security group `alb-sg` (remove default if unnecessary). Listener HTTP:80 forwards to `app-tg`. Create and wait for Active. Before healthy instances exist, a 503 response is expected. Evidence: `04-load-balancer-details.webp`, `04b-listener-rules.webp`.

## 6 — Auto Scaling Group `app-asg`
EC2 → Auto Scaling Groups → Create. Name `app-asg`; launch template `app-template`, default version. Select project VPC and the same two public subnets. Attach to existing target group `app-tg`. Enable ELB health checks; grace period 120 seconds. Capacity desired 2, min 2, max 4. Optional lab policy: target tracking on average CPU utilization, target 50%. Add tag Name=`app-web` and enable Tag new instances. Create. Evidence: `05-auto-scaling-group.webp`; capture Activity tab too if required by coursework.

## 7 — Validate
Wait for user data to finish and instances to register. EC2 → Target Groups → `app-tg` → Targets: both should be Healthy. Capture `06-target-health.webp`. Open the ALB DNS name with `http://`; page should show instance ID and AZ. Refresh several times and capture `07-live-test.webp`.

## 8 — Failure/recovery test
Terminate one instance managed by `app-asg`. Watch ASG Activity for replacement. Wait for the replacement to pass target health checks, then reload the ALB address and verify the site remains available. Capture evidence/results if required.

## 9 — Cleanup
Delete ASG and terminate its instances; delete ALB; delete target group; delete launch template; then delete the two security groups after nothing references them. Delete VPC/subnets/route tables/Internet Gateway only if they were created solely for this lab. Check AWS Billing/Cost Explorer afterward.

## Troubleshooting
- Unhealthy targets: verify Apache/user data, TCP 80 from `alb-sg` to `app-sg`, target path `/`, and same VPC.
- ALB 503: no healthy targets may be registered yet; check target health and wait for bootstrapping.
- Site unreachable: confirm internet-facing ALB, public subnet routes to Internet Gateway, listener HTTP/80, and `alb-sg` inbound HTTP.
- Package install fails: confirm instances have outbound internet through the public subnet route and launch template network settings.
- User data failure: inspect EC2 system log or `/var/log/cloud-init-output.log` from the instance.
