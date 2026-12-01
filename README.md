# AWS CloudWatch Monitoring

Monitoring an EC2 instance with Amazon CloudWatch. A CPU alarm triggers an email alert through SNS.

**Author:** Bharath Gouda

## Tech Used
- AWS EC2
- Amazon CloudWatch
- Amazon SNS
- AWS IAM

## What I Built
1. Launched an EC2 instance and attached an IAM role.
2. Created a CloudWatch alarm for high CPU usage.
3. Connected the alarm to an SNS topic with an email subscription.
4. Triggered the alarm and received the email alert.
## Proof of Success

### 1. CloudWatch Alarm Triggered
![Alarm Graph](Alarm-Graph.png)

### 2. Email Alert Received
<img src="Email-Alert.png" alt="Email Alert" width="500">

### 3. IAM Role Attached to EC2
![IAM Role](IAM-Role.png)
