## What were the three commands used for the attack?
> The three commands used for the attack were:

* Get Credentials - First command when executed obtained security
credentials known as ****-WAF-Role account (an IAM account) for an
elevated role access AWS Web Application Firewall (WAF)
* List Buckets - Second command, when executed, used the security
credentials *****-WAF-Role account to list files and folders (aka S3 buckets)
* Download Files - Third command, when executed used the *****-WAF-Role
account to download files that were accessible by the credentials.
## What misconfiguration of AWS components allowed the attacker to access sensitive data?
There was a misconfiguration of the AWS Web Application Firewall.
Originating excessive permissions for an IAM role that allows access to private S3 buckets, the first command, when executed, obtained the security credentials of a known account, which in turn enabled access to some folders located in the company's Cloud .
The SSRF attack was used which tricks a server into executing commands on behalf of a remote server, allowing the user to treat the server as a proxy for their requests and gain access to non-public endpoints.
An EC2 instance was likely used to access the AWS metadata service, whose service is to provide temporary credentials that give the node access to other AWS services based on a permission policy defined in the instance's IAM. The application simply requests credentials from the metadata endpoint
periodically.
The S3 bucket determined that the third command when executed, extracted or copied the data from the folders or buckets in the Financial Institute storage space for which the stolen account had the necessary permissions.
## What are two of the AWS Governance practices that could have prevented such attack?
1. 	 Review all access paths and permissions from human identities or non-human identities (e.g., ec2
	 machine) to data storages (e.g., S3 buckets). Use Cloud Infrastructure Entitlement Management 		
	 (CIEM) solutions to automate the detection of over-privileged identities and over-exposed data.

2. 	 Use CloudTrail, CloudWatch, and/or AWS lambda services to review and automate specific actions
	 taken on S3 resources.

***
### Another AWS Governance Practices that could be used:
* 	 AWS lists a few basics here https://aws.amazon.com/premiumsupport/knowledge-center/secure-	
	 s3-resources/. Zscaler Workload Posture with Cloud Security Posture Management (CSPM) 	 	
	 automates 100’s of these policies. It provides security and compliance views across all AWS, 	 	
	 including verification of the use of version 2 of the EC2 Metadata service instead of version 1 that
	 would have prevented the compromise of the credentials.
*  	 Ensure each application, EC2 instance, or autoscaling group has its own IAM role. Do not share roles
	 across unrelated applications.
*	 Scope the permissions of each role to enable access only to the AWS resources required. The 	 	
	 “WAF” role described above did not require access to list S3 buckets “in the normal course of 	 	
	 business” (according to the indictment).
* 	 If possible, include a “Condition” statement within the IAM role to scope the access to known IP 	 	
	 addresses or VPC endpoints.
* 	 Don't allow EC2 instances to have IAM roles that allow attaching or replacing role policies in any 	 	
	 production environment.
* 	 Clean up unused cloud resources (especially EC2 instances and S3 buckets) leftover from prior 	 	
	 development or production debugging efforts.
***
source
[Lessons Learned from the Capital One Data Breach](https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)