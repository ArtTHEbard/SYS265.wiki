> NMCLI was a command line utility for performing various commands on the CentOS OS.  In this lab, I used nmcli to configure my networking.
* Set IP Address: `$ nmcli con mod ens192 ipv4.addresses 192.168.2.20/24`
* Set Gateway: `$ nmcli con mod ens192 ipv4.gateway 192.168.2.1`
* Set DNS: `$ nmcli con mod ens192 ipv4.dns “8.8.8.8”`
* Set DHCP to static: `$ nmcli con mod ens192 ipv4.method manual`
* Apply changes: `$ nmcli con up ens192`

* NOTE: I had an issue with nmcli that completely took the lab offline.  If you don't include the '/24' in the Ip address command, it will default to the /32 netmask.