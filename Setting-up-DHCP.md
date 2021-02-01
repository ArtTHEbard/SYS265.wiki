### Setting Up DHCP in Bard Net using Pfsense
* My first step was to log into WKs01 using an admin account. 
* I browsed to 10.0.5.2 in order to access my firewall dashboard. Logged in using the admin creds
* Under "Services" selected DHCP Server, and checked "Enable". 
* I edited my settings to reflect the following info:
  * Range: 10.0.5.150-10.0.5.175
  * Subnet Mask 255.255.255.0
  * Router: 10.0.5.2
  * DNS: 10.0.5.5
* Hit Save. Changed Wks01 Adapter to automatically get IP from DHCP