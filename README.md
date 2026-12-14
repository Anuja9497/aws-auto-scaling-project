# AutoWeb – Highly Available Web Hosting and Auto Scaling on AWS

A web tier on AWS that stays available if an instance or Availability Zone fails, and scales with CPU load.

## Architecture
- Custom VPC (10.20.0.0/16) with two public subnets in separate Availability Zones (us-east-1a and us-east-1b)
- Two t3.micro Amazon Linux 2023 EC2 web servers
- Application Load Balancer and target group with health checks
- Auto Scaling Group with a Launch Template (min 2, desired 2, max 3)
- CloudWatch alarms and SNS email notifications
- IAM role (AutoWeb-EC2-Role) for the EC2 servers and CloudWatch monitoring
- Web servers accept HTTP only from the load balancer's security group

## Scaling policy
Target tracking at 60% average CPU utilization.

## Testing
Load generated with stress-ng. CloudWatch triggered scale-out from 2 to 3 instances, then scale-in from 3 to 2 after the load stopped. SNS email notifications were delivered.

## Documentation
Full report with screenshots: [AutoWeb_Project.pdf](AutoWeb_Project.pdf)

## Author
Anuja Elsa Sajan – [LinkedIn](https://www.linkedin.com/in/anuja-elsa-sajan-919175301)
