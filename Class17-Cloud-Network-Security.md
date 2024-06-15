## What are some of the key features of the VPC model?
> VPCs key features of the VPC model:

* Agility: Control the size of your virtual network and deploy cloud resources whenever your business needs them. You can scale these resources dynamically and in real-time.

* Availability: Redundant resources and highly fault-tolerant availability zone architectures mean that your applications and workloads are highly available.

* Security: Because the VPC is a logically isolated network, your data and applications won’t share space or mix with those of the cloud provider’s other customers. You have full control over how resources and workloads are accessed, and by whom.

* Affordability: VPC customers can take advantage of the public cloud’s cost-effectiveness, such as saving on hardware costs, labor times, and other resources.

## What are the three tiers that comprise the three-tier architecture model?
* The web or presentation tier, which takes requests from web browsers and presents information that is created by, or stored within, the other layers to end users.

* The application tier, which houses the business logic and is where most processing takes place.

* The database tier, composed of database servers that store the data that is processed in the application tier.
To create a three-tier application architecture on a VPC, you assign each tier its own subnet, which will give it its own IP address range. Each layer is automatically assigned its own unique ACL.

## Describe the differences between a VPC and a VPN to someone you know from your previous job.
### Virtual Private Cloud (VPC)
A Virtual Private Cloud (VPC) is a virtual network dedicated to your AWS account. It is logically isolated from other virtual networks in the AWS cloud, allowing you to have complete control over your network environment.
> Concept:
* Imagine you have your own data center. In a traditional setup, this would be a physical space with servers, network equipment, and storage.
* A VPC is like having your own data center, but instead of physical infrastructure, it’s all virtual and hosted in the cloud (like AWS).
> Key Points:
* Private Network in the Cloud:
A VPC allows you to create a logically isolated network within a cloud provider’s environment, like AWS. It’s your own private space within the larger cloud infrastructure.
* Network Control:
You have full control over the network settings, including IP address ranges, subnets, route tables, and network gateways. This is similar to how you would set up and manage your own data center network.
* Security:
VPCs come with security features like security groups (virtual firewalls for instances) and network ACLs (access control lists for subnets). This helps you control inbound and outbound traffic to your resources.
* Isolation:
Your VPC is isolated from other customers’ VPCs, ensuring that your data and resources are separate and secure.
### Virtual Private Network (VPN)
A VPN is a secure connection over the internet that allows remote devices or networks to connect to a private network, as if they were directly connected to that private network. It’s often used to connect remote workers or branch offices to a company's internal network.
> Concept:
* Think of a VPN like a secure, encrypted tunnel that connects different networks over the internet. It allows devices or networks to communicate as if they were directly connected.
> Key Points:
* Secure Connection:
A VPN provides a secure way to connect remote devices or networks to your main network. This is especially useful for remote workers or connecting branch offices.
* Encryption:
The data traveling through a VPN is encrypted, ensuring that sensitive information remains private and secure, even over public internet connections.
* Remote Access:
Employees working from home can use a VPN to securely connect to the company’s internal network, accessing files, applications, and services as if they were in the office.
* Network Extension:
VPNs can also connect different office locations securely over the internet, effectively extending the company’s internal network across multiple sites.


***
[What is a virtual private cloud (VPC)](https://www.ibm.com/topics/vpc)