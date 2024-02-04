What are some of the IoCs that GuardDuty can detect?
- Compromised EC2 instances/containers serving malware or mining bitcoin
- Unusual API calls like password policy changes
- Unauthorized infrastructure deployments in new regions
- Escalation of privileges
- Use of exposed credentials
- Communication with malicious IP addresses/domains

### What are some of the data sources which GuardDuty can use?
- CloudTrail management events and logs
- VPC Flow Logs
- DNS Logs
- Kubernetes Audit Logs
- RDS Login Activity
- S3 Data Events
- EBS Volume Activity
- Lambda Function Activity

### How does GuardDuty use access behavior to spot potential malicious activity?
GuardDuty analyzes account access patterns to detect unusual activity that could indicate credential compromise. For example, it can detect things like infrastructure deployments in unused regions, unusual API calls, sudden increase in read volume from S3, and changes like weakened password policies. So by profiling normal account behavior and access patterns, GuardDuty can flag anomalies that could signify unauthorized access.

### Sources:
https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html

### Things I want to learn more about