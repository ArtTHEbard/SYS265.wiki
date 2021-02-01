* From MGMT01, I was able to initiate a remote powershell window on ad01 by selecting "Windows Powershell" from the list of options in the "All Servers" page. 
* I issued the following command to allow remote control over the server:
  * Set-NetFirewallRule -DisplayGroup "Remote Event Log management" -Enabled True