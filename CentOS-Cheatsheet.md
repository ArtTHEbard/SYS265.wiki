### Making New Users
* adduser name
* passwd name
* gpasswd -a name wheel (sudo)

### Setting up Network
* edit /etc/sysconfig/network-scripts/'network adapter'
* To set to static:
  * Change BOOTPROTO to none
  * Add the following fields: IPADDR, PREFIX, GATEWAY, DNS1

### Add domain
* `yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python`
* Update /etc/hosts and /etc/resolv.conf to add AD/DNS servers. 
  * /etc/hosts: IP ADDRESS   AD SERVERNAME  adserver
  * /etc/resolv.conf: servername  IPADDRESS
* Join domain using realmd
  * `realm join --user=tech adserver.example.com`

### Configure SSH
* edit the /etc/ssh/sshd_config and change PermitRootLogin yes to PermitRootLogin no
* Add the line "AllowUsers username" at the end of the file to reflect a sudo user you have created. 
* systemctl restart NetworkManager
