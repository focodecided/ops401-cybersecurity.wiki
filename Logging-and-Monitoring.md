## Explain CloudWatch Events to a non-technical friend.
CloudWatch Events is like an event scheduler or calendar for AWS services. You can use it to say "when this thing happens in AWS, trigger this other thing". For example, you could say "when an EC2 instance is launched, send me an SMS message", or "every day at noon, run this backup script". It's an easy way to set up automation and scheduling without writing code.

## What do CloudWatch Logs helps us achieve?
CloudWatch Logs helps us centralize log data from all our AWS services and servers in one place for troubleshooting and analysis. We can search through the logs to find errors, see usage patterns, set up real-time streaming of log events to other services, and more. It's like a central log archive that integrates with AWS.

## What capabilities does CloudWatch Anomaly detection have?
CloudWatch Anomaly Detection uses machine learning to automatically:
- Learn normal metric patterns
- Detect when current metrics fall outside expected ranges
- Create alarms to notify us of anomalies
Requires minimal user configuration

## Source: https://www.citrusconsulting.com/introduction-to-aws-cloudwatch/
## Things I want to learn more about