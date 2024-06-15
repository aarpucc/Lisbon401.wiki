## List 2 differences between firewalls and an IDS?
> Functionality and Purpose:

* Firewall: Acts as a barrier between a trusted internal network and untrusted external networks (like the internet). It primarily controls incoming and outgoing network traffic based on predetermined security rules (e.g., allow, deny).
* IDS (Intrusion Detection System): Monitors network or system activities for malicious activities or policy violations. It detects and alerts on suspicious behavior but does not actively block traffic like a firewall.
> Scope of Monitoring:

* Firewall: Focuses on traffic at the network level (IP addresses, ports, protocols). It applies rules to determine whether traffic should be allowed or blocked based on predefined policies.
* IDS: Analyzes network or system events, looking for indications of potential security incidents or breaches. It examines traffic patterns, anomalies, and signatures to identify malicious activities.
## Under what circumstances would you choose a network-based IDS over a host-based IDS?
> Network-based IDS (NIDS) monitors network traffic in real-time and is suitable in the following circumstances:

* Network Visibility: When you need to monitor all traffic passing through a specific network segment or perimeter, regardless of the number of hosts or devices involved.

* Centralized Monitoring: When you prefer centralized monitoring and analysis of network traffic for multiple hosts or devices within a network segment, rather than deploying and managing agents on each individual host.

* Detection of External Threats: To detect and alert on suspicious activities originating from external sources before they reach individual hosts or devices.
## Name 3 major drawbacks of a NIDS?
* Encrypted Traffic: NIDS may struggle to inspect encrypted traffic (e.g., HTTPS) without SSL decryption capabilities, limiting its effectiveness in detecting threats hidden within encrypted communications.

* High Volume of False Positives: Without proper tuning and configuration, NIDS can generate a significant number of false positives, leading to alert fatigue and potentially causing security analysts to overlook real threats.

* Inability to Analyze Host-specific Events: NIDS primarily focuses on network-level events and may not have visibility into host-specific activities or file system changes that a host-based IDS (HIDS) can provide. This limitation can hinder comprehensive threat detection and response capabilities.



***
[Pros & Cons of intrusion detection systems](https://www.rapid7.com/blog/post/2017/01/11/the-pros-cons-of-intrusion-detection-systems/)

***
[Network instrusion detection and prevention](https://www.youtube.com/watch?v=hEgWPWIuq_s)