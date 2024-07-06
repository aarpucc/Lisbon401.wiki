
***
## Explain some specifics of why a hacker might want to clear log files to a family member. Do not use the example from the article.
"Imagine log files as security cameras on a computer system. They record every action and activity that occurs on the computer. Now, imagine that a thief sneaks into a house with security cameras. If the thief doesn't want to be caught, he would attempt to erase or destroy the recordings from these cameras.
Likewise, a hacker deletes the files with the logs to eliminate evidence of their actions, making it very difficult to understand what the hacker did, how they accessed them and how they compromised the security systems.
***

## What are three methods by which you can clear logs in a Windows system?
### Using the Event Viewer GUI:
* Open the Event Viewer.
* Navigate to the log you want to clear (e.g., Application, Security, System).
* Right-click on the log and select "Clear Log...".

### Using PowerShell:
* You can use the Clear-EventLog cmdlet to clear logs.
* Example: To clear the System log:
> powershell> 
Clear-EventLog -LogName System

### Using wevtutil Command:
* The wevtutil command-line utility can be used to clear logs.
* Example: To clear the Application log:
> cmd> 
Copy code
wevtutil cl Application

***

## What are the four steps in the process of covering your tracks.
### Clearing Logs:
* Purpose: Erase evidence of actions and presence on the system.
* Methods: Use Event Viewer, PowerShell (Clear-EventLog), or wevtutil.
### Deleting Temporary Files and Evidence:
* Purpose: Remove any temporary files, caches, or artifacts that might indicate malicious activity.
* Methods: Manually delete files, use commands like del or Remove-Item in PowerShell, or employ disk cleanup utilities.
### Obfuscating or Modifying System Artifacts:
* Purpose: Make it difficult to trace actions back to the hacker.
* Methods: Change file timestamps, rename or move files, and edit registry entries to hide tracks.
### Restoring System State:
* Purpose: Ensure the system appears normal and unaltered to avoid detection.
* Methods: Restore default settings, disable debugging tools or monitoring systems re-enabled during the attack, and remove any backdoors or malware left on the system.
