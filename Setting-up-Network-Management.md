### Configure fw01
* To start the process, I accessed the Pfsense dashboard from WKS01. under "Services, I selected "SNMP". I filled out the dameon info to reflect the following:
  * Location: 194 St Paul
  * Contact: Sam Johnson
  * Community String: Bard
  * Bind INterface: LAN
* Restart the service. 
### Configure Nmon1
* I then configure nmon1 VM to act as a management client.
* I installed net-snmp-utils and used it to check some info about other machines on the network. 
  * snmpwalk -Oa -c {Community String] -v2c [machine name]
### Configure Web01
* I then configured web01 to act as a SNMP Server
  * install net-snmp-utils net-snmp
  * I edited the /etc/snmp/snmpd.conf file with the following text:
    * com2sec myNetwork 10.0.5.0/24 Bard
    * group myROGroup v2c myNetwork
    * view all included .1 80
    * access myROGroup "" any noauth exact all none
* Make sure to allow port 161/udp through firewall!
### Configure Windows Servers
* Next I enabled SNMP on AD01 and MGMT01. Using the Server Manager, I selected SNMP Service from the list of addable Features and installed it on both ad01, and MGMt01. 
  * On MGMT01, I installed SMTP Tools when asked. 
* Using the Computer Management option for ad01, I configured the SNMP services settings under:
  * Services and Applications/Services/SNMP Service/Security
  * I added my Community with my string info and set the Rights to READ ONLY. I then set the SNMP packets acceptance list to be nmon1, and restarted the service.
### Testing SNMP
* On my web01, I ran the command "tcpdump -i ens192 port 161 -c10 AAA" to capture packets coming over port 161
* This was able to let me capture SNMP packets coming from nmon1 going to web01 from the previously used **snmpwalk ** command, showing my community string in clear text. Yikes!