* To start the process, I accessed the Pfsense dashboard from WKS01. under "Services, I selected "SNMP". I filled out the dameon info to reflect the following:
  * Location: 194 St Paul
  * Contact: Sam Johnson
  * Community String: Bard
  * Bind INterface: LAN
* Restart the service. 
* I then configure nmon1 VM to act as a management client.
* I installed net-snmp-utils and used it to check some info about other machines on the network. 
  * snmpwalk -Oa -c {Community String] -v2c [machine name]
* I then configured web01 to act as a SNMP Server
  * install net-snmp-utils net-snmp
  * I edited the /etc/snmp/snmpd.conf file with the following text:
    * com2sec myNetwork 10.0.5.0/24 Bard
    * group myROGroup v2c myNetwork
    * view all included .1 80
    * access myROGroup "" any noauth exact all none
* Make sure to allow port 161/udp through firewall!
* Next I enabled SNMP on AD01 and MGMT01. Using the Server Manager, I selected SNMP Service from the list of addable Features and installed it on both ad01, and MGMt01. 
  * On MGMT01, I installed SMTP Tools when asked. 
