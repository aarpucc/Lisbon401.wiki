### Explain the levels of abstraction in AWS to someone without a technical background.
AWS, with its organization and structure, in terms of hardware, software and location resources, allows a total level of abstraction for the customer, so:
* Global Infrastructure:
AWS provides a global infrastructure consisting of data centers located in different places around the world. Think of these data centers as gigantic warehouses full of computers, storage devices and network equipment.
* Regions:
AWS divides the world into regions, which are like large geographic areas like countries or continents.
* Availability Zones:
Availability Zones (AZs) are isolated locations within a region where AWS operates its infrastructure. They are independent of each other, so if something goes wrong in one Availability Zone, it won't affect the others.
* Services:
In addition to several available locations, AWS offers a wide range of services, such as computing capacity, storage, databases and various applications. These services are like tools or utilities that you can use to create and run your applications.
* Management services:
AWS also provides management services using Amazon RDS, which will manage tasks like backups, updates, and scaling automatically.
* Abstractions:
At each level, AWS abstracts away the complexity inherent in managing physical infrastructure, meaning we don't have to worry about things like buying servers, configuring networking equipment, or dealing with power outages. Instead, we can stay focused on our business model without worrying about the details of how it works or is set up.
### What are the control plane and data plane responsible for in container abstraction?

### Where does AWS Lambda fall in the layers of abstraction and what makes it so special?
