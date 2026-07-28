# AWS Auto Scaling Lab

## Objective
Deploy a Hello World web app on EC2, create a custom AMI, and configure
an Auto Scaling Group (Min: 1, Desired: 2, Max: 3) behind an Application
Load Balancer, with a CPU-based scaling policy (target: 20% average CPU).

## Architecture
EC2 (Hello World app) → Custom AMI → Launch Template → Auto Scaling Group
→ attached to Target Group → behind an Application Load Balancer
→ CPU-based Target Tracking Scaling Policy

## Steps Performed
1. Launched an EC2 instance and deployed a Hello World app (Nginx)
2. Created a custom AMI from the configured instance
3. Created a Launch Template using the custom AMI
4. Created a Target Group and Application Load Balancer
5. Created an Auto Scaling Group (Min 1 / Desired 2 / Max 3) attached to the ALB
6. Configured a Target Tracking scaling policy (Average CPU Utilization, target 20%)
7. Load-tested using the `stress` tool to trigger scale-out
8. Verified scale-in after stopping the load

## Screenshots
See the `screenshots/` folder — numbered in order from setup through
scale-out and scale-in verification.

## Key Learnings
- AMIs freeze software state — anything installed after AMI creation
  won't exist on cloned instances
- Auto Scaling requires: Launch Template + Target Group + ASG + Scaling
  Policy all correctly linked together
- CloudWatch Alarms are auto-created by scaling policies — their absence
  is a fast way to confirm a policy didn't save correctly
- Security Groups must allow inbound traffic at every layer (ALB and EC2
  instances both need port 80 open)
