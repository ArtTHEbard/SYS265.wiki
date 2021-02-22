> My first refresher I needed was how to configure different aspects of Ubuntu.

### Using Netplan
* In order to set a static IP address in Ubuntu, edit the /elc/netplan/CONFIGFILENAME.yaml
* Add lines to the file to look like this:

network:
  
version: 2
  
renderer: networkd
  
ethernets:
    
enp0s3:
    
 dhcp4: no
     
addresses: [192.168.1.222/24]
     
gateway4: 192.168.1.1
     
nameservers:
      
addresses: [8.8.8.8,8.8.4.4]

* After this file is configured, use the command `netplan apply`

### Setting the Hostname

* To change the hostname in Ubuntu, use the command `sudo hostnamectl set-hostname HOSTNAME`
* Edit the /etc/hosts file to reflect this change for 127.0.0.1
* Edit the /etc/cloud/could.cfg file, and change the line "preserve_hostname:" from false to true. 

### Add new sudo user

* To add a new sudo user, first create the user: `adduser username`
* Use the command `usermod -aG sudo username` to add the user to the sudo file. 
* If this doesnt work, add the user to the /etc/sudoers file:
  * Add this line to the bottom: username ALL=(ALL) NOPASSWD:ALL

### Disabling Root SSH
* Very important: DO NOT ALLOW ROOT SSH LOGIN. BOD IDEA
* Edit the file /etc/ssh/sshd_config
* Modify the line"PermitRootLogin" from yes to no