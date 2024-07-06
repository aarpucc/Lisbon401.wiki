
***

## What is one of the major advantages of PowerShell Empire?
Main Advantage of PowerShell Empire is flexibility and comprehensive post-exploitation framework: One of the key advantages of PowerShell Empire is its ability to provide a comprehensive post-exploitation framework that leverages PowerShell to manage compromised systems. This allows attackers to easily perform a variety of post-exploitation activities, including privilege escalation, credential harvesting, lateral movement, and persistence, using built-in PowerShell commands and scripts.

***

## What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?

### APT groups known to use PowerShell Empire:
>*  APT33: An Iranian cyber espionage group.
>*  APT34: Also known as OilRig, another Iranian cyber espionage group.
>*  APT29: Also known as Cozy Bear, a Russian cyber espionage group.
>*  APT10: A Chinese cyber espionage group also known as Stone Panda or MenuPass.

Using PowerShell Empire typically falls into the “Command and Control” (C2) steps of the Cyber kill Chain. In step C2, attackers establish a command channel to remotely control infected hosts. They use PowerShell Empire to perform post-exploitation activities and achieve their goals.
***

## What are the four main components needed to pull off an attack using PS Empire?
Four main components required to carry out an attack using PowerShell Empire:
### Listener:
* Function: A listener is used to establish a connection between the compromised system and the attacker's system. Waits for incoming connections from agents and takes care of communication.
* Types different types of listeners such as HTTP, HTTPS, and SMB can be used.
### Internship:
* Function: A stager is a lightweight piece of code used to initiate the connection between the target system and the listener. You are responsible for offloading and running the agent payload at the target.
* Delivery methods: Stagers can be delivered using various methods, such as phishing emails, malicious documents, or vulnerability exploitation.
### Agent:
* Function: An agent is malware that resides on the compromised system. After the stager runs successfully, the agent deploys, establishes persistence, and communicates with the listener for further instructions.
* Capabilities: Agents provide various capabilities such as command execution, data exfiltration, and lateral movement.
### Module:
* Function: Modules are tools and scripts used by the agent to perform specific tasks on the compromised system. This may include built-in PowerShell commands, custom scripts, or pre-configured attack techniques.
* Examples: credential harvesting, network reconnaissance, privilege escalation, and data exfiltration modules.


***

***
source:
* [PowerShell Empire Framework Is No Longer Maintained](https://www.bleepingcomputer.com/news/security/powershell-empire-framework-is-no-longer-maintained/)
* [Hacking with Empire – PowerShell Post-Exploitation Agent](https://www.hackingarticles.in/hacking-with-empire-powershell-post-exploitation-agent/)