
# AWS Project 2 — Highly Available Web Application

Deployed a highly available web application on AWS using EC2, Application Load Balancer, Launch Template, and Auto Scaling across multiple Availability Zones.

## Project Implementation

| Implementation | Screenshot |
|---|---|
| **1. Application Load Balancer Security Group**<br>Created `alb-sg` to allow HTTP traffic from the internet on port 80. | ![ALB Security Group](screenshots/01a-alb-security-group.webp) |
| **2. EC2 Security Group**<br>Created `app-sg` to allow HTTP traffic only from the Load Balancer security group. | ![App Security Group](screenshots/01b-app-security-group.webp) |
| **3. Launch Template**<br>Configured `app-template` with Amazon Linux, t3.micro instance type, and web server configuration. | ![Launch Template](screenshots/02-launch-template.webp) |
| **4. EC2 User Data**<br>Automated Apache installation and configured the webpage to display instance ID and Availability Zone using EC2 metadata. | ![User Data](screenshots/02b-user-data.png) |
| **5. Target Group**<br>Created `app-tg` to register EC2 instances and route application traffic on port 80. | ![Target Group](screenshots/03-target-group.webp) |
| **6. Health Checks**<br>Configured HTTP health checks on `/` to monitor instance availability and ensure traffic reaches healthy targets. | ![Health Checks](screenshots/03b-health-checks.webp) |
| **7. Application Load Balancer**<br>Created internet-facing `app-alb` across two Availability Zones to distribute incoming traffic. | ![Load Balancer](screenshots/04-load-balancer-details.webp) |
| **8. Listener Configuration**<br>Configured HTTP port 80 listener to forward requests to the application target group. | ![Listener](screenshots/04b-listener-rules.webp) |
| **9. Auto Scaling Group**<br>Created `app-asg` using the launch template with desired capacity 2 and scaling limits of 2–4 instances. | ![Auto Scaling](screenshots/05-auto-scaling-group.webp) |
| **10. Target Health Verification**<br>Verified that EC2 instances registered with the target group and successfully passed health checks. | ![Target Health](screenshots/06-target-health.webp) |
| **11. Live Application Testing**<br>Accessed the application through the Load Balancer DNS and verified the serving instance and Availability Zone. | ![Live Website](screenshots/07-live-test.webp) |

## AWS Services Used

- Amazon EC2
- Application Load Balancer
- Auto Scaling Group
- Launch Template
- Target Groups
- VPC and Security Groups
- Availability Zones

## Outcome

Successfully deployed and tested a highly available web application with load balancing, health monitoring, and automatic EC2 instance management across multiple Availability Zones.
