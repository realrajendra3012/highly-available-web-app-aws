# Project 2 — Highly Available Web App on AWS

Hands-on AWS lab: a small HTTP website behind an internet-facing Application Load Balancer (ALB), with EC2 instances managed by an Auto Scaling Group (ASG) across two Availability Zones. This repository contains the deployment guide, EC2 user-data script, sample page, and console screenshot evidence.

> **Lab/demo only:** not a production-ready architecture. Review security and cost before extending it.

## Architecture

```text
Internet --HTTP:80--> Application Load Balancer (app-alb / alb-sg)
                              |
                              v
                   Target group (app-tg / HTTP:80)
                       /                 \\
             EC2 web server         EC2 web server
             ap-southeast-2a         ap-southeast-2b
              app-sg inbound HTTP only from alb-sg
                       \\                 /
                  Auto Scaling Group (app-asg)
                 desired 2 / min 2 / max 4
```

## AWS resources

| Resource | Name | Main configuration |
|---|---|---|
| ALB security group | `alb-sg` | HTTP/80 from `0.0.0.0/0` |
| App security group | `app-sg` | HTTP/80 source is `alb-sg` only |
| Launch template | `app-template` | Amazon Linux, `t3.micro`, `app-sg`, user data installs Apache |
| Target group | `app-tg` | Instances, HTTP/80, path `/`, success code 200 |
| Application Load Balancer | `app-alb` | Internet-facing, two AZs, HTTP/80 forwards to `app-tg` |
| Auto Scaling Group | `app-asg` | Desired 2, min 2, max 4; attached to `app-tg` |

## What the user-data script does

[`scripts/user-data.sh`](scripts/user-data.sh) installs and starts Apache, reads the EC2 instance ID and Availability Zone from the Instance Metadata Service using IMDSv2, and writes those values to the default page. Refreshing the ALB DNS address can demonstrate requests reaching different instances.

## Deployment

Follow the detailed AWS console walkthrough in [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md). In summary:

1. Ensure the project VPC has two public subnets in different AZs and an Internet Gateway route.
2. Create `alb-sg` and `app-sg` with restricted inbound rules.
3. Create `app-template` and paste the user data script.
4. Create `app-tg` and configure HTTP health checks on `/`.
5. Create internet-facing `app-alb` in both AZs; listener HTTP/80 forwards to `app-tg`.
6. Create `app-asg` across both subnets, desired/minimum 2, maximum 4; enable ELB health checks.
7. Wait until two targets are healthy, then test the ALB DNS name.
8. Test instance replacement and clean up resources afterward.

## Screenshots / evidence

Images are in [`screenshots/`](screenshots/):

| File | Evidence |
|---|---|
| `01a-alb-security-group.webp` | ALB SG inbound HTTP/80 from internet |
| `01b-app-security-group.webp` | App SG inbound HTTP/80 from ALB SG |
| `02-launch-template.webp` | Launch template configuration |
| `02b-user-data.png` | EC2 user data |
| `03-target-group.webp` | Target group details |
| `03b-health-checks.webp` | Health-check settings |
| `04-load-balancer-details.webp` | ALB details / DNS / AZs |
| `04b-listener-rules.webp` | HTTP listener forwarding to target group |
| `05-auto-scaling-group.webp` | ASG capacity and launch template |
| `06-target-health.webp` | Target health evidence |
| `07-live-test.webp` | Browser page displaying instance ID and AZ |

## Validation checklist

- [ ] ALB is Active and configured across two AZs.
- [ ] Listener HTTP/80 forwards to `app-tg`.
- [ ] ASG desired/minimum is 2 and maximum is 4.
- [ ] Two targets become Healthy.
- [ ] ALB DNS serves the page.
- [ ] Refreshes eventually show different instance IDs/AZs.
- [ ] Terminate one managed instance and verify ASG launches a replacement.
- [ ] Confirm the replacement becomes healthy and the site remains reachable.

## Cleanup — avoid unexpected AWS charges

1. Delete `app-asg` and confirm termination of its instances.
2. Delete `app-alb`.
3. Delete `app-tg`.
4. Delete `app-template`.
5. Delete `app-sg` and `alb-sg` once no resources reference them.
6. Delete VPC/subnets/routes/Internet Gateway only if created exclusively for this lab and unused elsewhere.
7. Review AWS billing after cleanup. ALBs and running EC2 instances may incur charges.

## Repository layout

```text
ha-web-app-repo/
├── README.md
├── docs/DEPLOYMENT.md
├── scripts/user-data.sh
├── website/index.html
└── screenshots/   # AWS console evidence
```

Add your class/module details and assessment-specific notes before submission. Never upload credentials, private keys, or account secrets.
