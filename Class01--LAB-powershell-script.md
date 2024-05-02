 # Name file lockscreen.ps1
 # Define screen lock timeout in seconds 60 seconds
 $timeoutSeconds = 60

 # Set screen lock timeout via registry

 # Set path to registry configuration screen protection
 $regPath = "HKCU:\Control Panel\Desktop"

 # Set the path, name and value where configuration will be applied
 Set-ItemProperty -Path $regPath -Name ScreenSaveTimeOut -Value $timeoutSeconds
 Set-ItemProperty -Path $regPath -Name ScreenSaverIsSecure -Value 1
 Set-ItemProperty -Path $regPath -Name ScreenSaveActive -Value 1

 # Apply changes immediately on windows
 RUNDLL32.EXE user32.dll,UpdatePerUserSystemParameters