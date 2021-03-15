> Cockpit is a management tool that runs on CentOS 8.  This guide shows how to set up, configure, and use this powerful management tool. 

### Installing Cockpit
* CentOS8: `sudo dnf install cockpit`
* Ubuntu: `sudo apt install cockpit`
* CentOS7: `sudo yum install cockpit`

### Configuring Cockpit Controller
* `sudo systemctl enable cockpit.socket`
* `sudo dnf install cockpit-dashboard`
* `sudo systemctl restart cockpit` 
* `firewall-cmd --add-service=cockpit --permanent`

* NOTE: I had an issue where cockpit kept turning off, if there are connection issues, ensure that cockpit is running. 

## Using Cockpit

### Adding managed hosts to domain
* In order to add a managed host to a domain, select the Overview tab, then under Configuration, select the "Join Domain".  I added my domain name, logged in with my domain admin account, and once that was done, I was able to log into Cockpit with my Domain Admin account. 

### Adding Domain Admins to Sudoers File
* I had to log in as my local admin account for this. 
* In the terminal tab in Cockpit, I elevated to admin and edited the `/etc/sudoers.d/sys265`.
* By adding the following line to the file, I was able to add the domain admins as passwordless sudo users: `"%domain admins@bard.local" ALL=(ALL) NOPASSWD:ALL`
* After saving this, I was able to log back in to Cockpit as my domain admin and elevate to sudo in the terminal. 