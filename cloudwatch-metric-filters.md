# AWS CloudTrail and CloudWatch Security Monitoring Project

## Introduction

This project focuses on configuring AWS CloudTrail and Amazon CloudWatch to monitor security-related activities within an AWS environment.

AWS CloudTrail records account activity and API calls, providing visibility into actions performed by users, roles, and AWS services. Amazon CloudWatch is used to monitor these activities by creating metric filters and alarms that help identify potentially suspicious behaviour.

The main goal of this project is to build a basic cloud security monitoring solution that can detect important security events and improve visibility into an AWS environment.

## Project Objectives

- Configure AWS CloudTrail to record AWS account activities.
- Integrate CloudTrail with Amazon CloudWatch Logs.
- Create CloudWatch metric filters to identify security-related events.
- Configure CloudWatch alarms for suspicious activities.
- Monitor security events within the AWS environment.
- Apply cloud security monitoring best practices.

## Tools and Services Used

- AWS CloudTrail
- Amazon CloudWatch
- Amazon S3
- AWS Identity and Access Management (IAM)
- AWS Management Console

## Project Phases

### Phase 1: AWS CloudTrail Configuration

Configure CloudTrail to record AWS account activities and API events.

### Phase 2: CloudTrail Integration with CloudWatch

Configure CloudTrail to send log events to a CloudWatch Logs log group for monitoring and analysis.

### Phase 3: CloudWatch Metric Filters

Create metric filters to detect specific security-related events within CloudTrail logs.

### Phase 4: CloudWatch Alarms

Configure CloudWatch alarms to monitor metric filter results and identify potentially suspicious activities.

### Phase 5: Testing and Validation

Generate test security events and verify that CloudWatch metric filters and alarms work as expected.

## Security Benefits

- Improved visibility into AWS account activities.
- Detection of potentially suspicious API calls.
- Monitoring of security-related events.
- Improved incident detection and response.
- Better understanding of AWS cloud security monitoring.

## Project Status

In Progress

## Lessons Learned

This project helped me understand how AWS CloudTrail records account activities and how Amazon CloudWatch can be used to monitor security events.

I also gained practical experience configuring log integration, metric filters, and security monitoring within AWS.


### Step 1: Configure CloudTrail to Send Logs to CloudWatch

I enabled CloudWatch Logs within my AWS CloudTrail trail configuration.

I configured a CloudWatch Logs log group and an IAM role to allow CloudTrail to deliver its log events to CloudWatch.

This integration provides a central location to monitor and analyse AWS account activities.

#### Screenshot Evidence

![CloudTrail CloudWatch Logs Configuration](screenshots/01-cloudtrail-cloudwatch-logs-configuration.png)


## Step 2: Access CloudTrail Log Group

I accessed the CloudWatch Log Groups section and located the log group connected to my CloudTrail trail.

This log group stores AWS account activity logs, which will be used to create metric filters for security monitoring.

**Log Group Name:** `aws-cloudtrail-logs-888xxxxxxxxxxx`

### Screenshot

![CloudTrail Log Group](screenshots/01-cloudtrail-log-group.png)


## Step 2: Review CloudTrail Log Group Details

I opened the CloudTrail log group in Amazon CloudWatch and reviewed its configuration.

The log group currently has no metric filters configured. I will create metric filters to monitor security-related events, including failed AWS Console login attempts.

### Screenshot

![CloudTrail Log Group Details](screenshots/02-cloudtrail-log-group-details.png)




## Step 3: Configure CloudWatch Alarm Notifications

I configured Amazon CloudWatch to send email notifications when the failed console login alarm enters the `In alarm` state.

I created an Amazon SNS topic named `CloudTrailSecurityAlerts` to manage security alert notifications.

An email endpoint was added to receive notifications when the alarm threshold is exceeded.

### Screenshot

![Configure SNS Notifications](screenshots/08-configure-sns-notifications.png)

### Security Purpose

- Receive email notifications about failed AWS Console login attempts.
- Improve visibility of suspicious login activity.
- Support timely security monitoring and incident response.
