## What are some of the IoCs that GuardDuty can detect?
GuardDuty can detect:
### Network and Host-Based Threats
* Unusual API Calls:
Detection of suspicious API activities, such as those indicative of reconnaissance or privilege escalation attempts.
* Port Scanning:
Identification of port scanning activities that suggest an attacker is looking for open ports and vulnerabilities.
* SSH Brute Force Attacks:
Detection of attempts to gain unauthorized access to instances via SSH brute force attacks.
* Suspicious IP Traffic:
Alerts for traffic to or from known malicious IP addresses, such as those associated with botnets, command and control servers, or other malicious actors.
* Data Exfiltration:
Monitoring for data exfiltration activities, such as large volumes of data being transferred to unusual or suspicious IP addresses.
### S3-Related Threats
* S3 Bucket Policy Changes:
Detection of changes to S3 bucket policies that could indicate an attempt to make the bucket public or accessible to unauthorized users.
* S3 Block Public Access Disabled:
Alerts when the block public access settings for an S3 bucket are modified, which could expose sensitive data.
### Instance-Based Threats
* Compromised Instances:
Detection of instances communicating with known malicious IPs or domains, indicating a potential compromise.
* Malware Infections:
Identifying instances exhibiting behavior consistent with malware infections, such as connecting to a known malware distribution site.
* Unauthorized Access:
Detection of unusual login patterns or access from unfamiliar locations, indicating potential unauthorized access.
### IAM and Credential-Based Threats
* Anomalous IAM User Activity:
Detection of unusual IAM user activity, such as actions from unexpected geolocations or accessing services not typically used by the user.
* Compromised Credentials:
Alerts when credentials are used from IP addresses associated with known malicious activity or unusual patterns.
General Indicators of Compromise
* Reconnaissance Activity:
Detection of reconnaissance activities, such as DNS requests to domains associated with malicious intent or attempts to gather information about the infrastructure.
* Denial-of-Service Attacks:
Identifying traffic patterns that suggest a potential Denial-of-Service (DoS) attack.
* Cryptocurrency Mining:
Detection of instances being used for cryptocurrency mining activities, which can indicate unauthorized use of resources.


> IOCS(Indicators of Compromise): are pieces of evidence that suggest a security breach or malicious activity has occurred within a network, system, or environment. They are essential for identifying, detecting, and responding to potential security incidents.  
***

***

## What are some of the data sources which GuardDuty can use?
Amazon GuardDuty uses various data sources to detect potential threats and suspicious activities in your AWS environment, some of there are:
> VPC Flow Logs
* Description: VPC Flow Logs capture information about the IP traffic going to and from network interfaces in your VPC.
* Use Case: Helps detect unusual patterns in network traffic, such as unexpected data exfiltration, internal port scanning, or connections to known malicious IP addresses.
> DNS Logs
* Description: DNS logs contain data about DNS queries made within your AWS environment.
* Use Case: Assists in identifying potentially malicious domain requests, DNS tunneling, or communication with command and control (C2) servers.
> CloudTrail Management Events
* Description: AWS CloudTrail records API calls made in your AWS account, including who made the call, when it was made, and what the call was for.
* Use Case: Useful for detecting unauthorized API activity, such as unusual changes to security groups, creation of new IAM users, or attempts to disable logging.
> CloudTrail S3 Data Events
* Description: These events provide detailed data access information for objects stored in Amazon S3.
* Use Case: Helps monitor and detect suspicious data access patterns, such as unauthorized access to sensitive data or attempts to enumerate S3 buckets.
## How does GuardDuty use access behavior to spot potential malicious activity?
> Data Collection: GuardDuty continuously monitors various data sources that capture user and resource access behavior. These sources include:
* CloudTrail Event Logs: Logs API calls made to AWS services, providing insights into how users are interacting with your resources.
Amazon Virtual Private Cloud (VPC) Flow Logs: Records network traffic flowing in and out of your VPC, revealing access attempts from different IP addresses.
* DNS Query Logs: Tracks DNS queries made from within your VPC, helping to detect suspicious domain lookups.
* Amazon Simple Storage Service (S3) Data Events: Monitors activity related to S3 buckets, such as object access, deletion, or modification.
* Other AWS Services: GuardDuty can integrate with additional AWS services to gather relevant access behavior data.
> Baseline Establishment: Using machine learning, GuardDuty establishes a baseline of "normal" access behavior for your AWS accounts, workloads, and data. This baseline considers historical data patterns and takes into account factors like:
* Typical user activity patterns (e.g., login times, resources accessed)
* Frequency and location of access attempts
* Types of API calls made
> Anomaly Detection: Once the baseline is established, GuardDuty continuously monitors for deviations from this normal behavior.  If it detects significant discrepancies, it might flag them as potential security threats. Examples of suspicious access behavior include:

* Unusual Login Attempts: Logins from unrecognized locations, unexpected times, or using compromised credentials.
* Excessive API Calls: A sudden surge in API calls to specific services, especially from unauthorized sources.
* Suspicious Data Access: Access attempts to sensitive data stores or S3 buckets from unusual locations or users.
* Unauthorized Resource Access: Attempts to access resources outside a user's typical permissions.
> Finding Generation and Alerting: When GuardDuty detects a potential security risk based on access behavior analysis, it generates a finding. This finding will include details like the nature of the suspicious activity, the affected resources, and the potential severity of the threat. You can configure GuardDuty to send alerts via email, integrate with Security Hub, or trigger automated remediation actions based on the severity.

***
source:

***

[What is Amazon GuardDuty?](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)

***

[Video Introduction GuardDuty](https://www.youtube.com/watch?v=czsuZXQvD8E)
***
