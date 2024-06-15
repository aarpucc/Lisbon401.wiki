## You just got a new job as a Cyber Threat Analyst, how would you explain your role to a family member?
I think the best way, it is him Imagine that i'm a detective for the digital world! As a Cyber Threat Analyst, I'll be like a detective who tracks down and analyzes threats to computer systems and networks. I'll use my computer skills to investigate suspicious activity, like hackers trying to break in or malware trying to steal information. My goal is to identify these threats before they can cause any damage and keep our systems safe.
## Explain what makes PowerShell such an effective attack vector.
PowerShell is an ideal channel to carry out these attacks due to its widespread deployment and access to all parts of a host through the .NET framework. Additionally, it is easy to develop scripts applicable to payload delivery, and because PowerShell is a trusted application, it will almost always be allowed to run scripts with impunity, some other reasons are:
> Pre-installed on Windows:
* PowerShell comes pre-installed on most Windows machines, eliminating the need for attackers to install additional software, reducing suspicion.
> Scripting and Automation PowerShell's strength lies in its scripting capabilities. Attackers can leverage these to automate complex tasks, such as:
* Downloading malicious payloads.
* Moving laterally across a network to compromise other systems.
* Exfiltrating sensitive data.
* Disrupting system operations.

> Fileless Attacks:  PowerShell can be used to execute commands directly in memory, bypassing traditional file-based detection methods. This makes attacks stealthier and harder to trace.
* Versatility:  PowerShell can interact with various .NET libraries, granting attackers access to a vast range of functionalities for compromising systems.
* Remote Connectivity:  PowerShell allows establishing remote connections for administration. Attackers can exploit this for remote access and control of compromised machines.

## What are two things you can do to mitigate attacks that leverage PowerShell?
1. Limit User Permissions: Implement the principle of least privilege. Grant users only the minimum level of access required for their tasks. This reduces the potential damage if their credentials are compromised and used to run malicious PowerShell scripts.
2. Configure detailed logging for PowerShell activity, capturing information like scripts executed, users involved, and timestamps. Integrate these logs with a Security Information and Event Management (SIEM) system for centralized analysis and correlation with other security events. This allows to identify patterns and anomalies that might indicate malicious PowerShell usage.

***

***
[Cyber Threat Analyst: Key Job Skills](https://www.spiceworks.com/it-security/vulnerability-management/articles/cyber-threat-analyst-key-jobs-and-salary/)

***
[Tracking, Detecting, and Thwarting PowerShell-based Malware and Attacks](https://www.trendmicro.com/vinfo/us/security/news/cybercrime-and-digital-threats/tracking-detecting-and-thwarting-powershell-based-malware-and-attacks)