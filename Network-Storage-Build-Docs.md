## NextCloud External Storage Project
***
### Network Configuration:
* fw01-group4: 192.168.1.1 (Firewall)
* ad01-group4: 192.168.1.2 (Windows Server Core: AD, DNS)
* mgmt01-group4: 192.168.1.10 (Windows Server Core: Managing remote devices)
* Ubuntu1-group4: 192.168.1.11 (Ubuntu: Hosting Nextcloud server and MariaDB)
* ubuntu2-group4: 192.168.1.12 (Ubuntu: Hosting SFTP server)
* Win10-group4: 192.168.1.13 (Windows 10: Hosting SFTP server)
* Gateway set to 192.168.1.1, DNS set to 192.168.1.2
***
### Network Architecture Drawing
![](https://github.com/ArtTHEbard/SYS265/blob/main/Blank%20Diagram.jpeg)
***
### Build Documentation
**Nextcloud**
* Network all of machines onto the group4.local domain, and ensure DNS and ping connectivity to all machines. Use my [docker guide](https://github.com/ArtTHEbard/SYS265/wiki/Docker-Configuration-and-Usage.) to install and configure docker on Ubuntu1-group4.  
* Once docker is installed, configure your dockerfile to build the Nextcloud storage service, and a small MariaDB for the service to use.  Our full dockerfile can be found [here.](https://github.com/ArtTHEbard/SYS265/blob/main/netstor/docker-compose.yml)
* The firewall needs to be configured to allow connections to the NextCloud service by allowing port 8080.
  * `sudo ufw allow 8080/tcp`
* After this, you should be able to visit our Nextcloud installation by going to http://192.168.1.11:8080. 
  * **If you cannot reach this stage, run the command `docker ps` and ensure that the MariaDB and Nextcloud are running and on the right ports.**
  * Create an admin account by filling out the first two fields on the first time installation screen.
  * Under the storage section, select "Mariadb"
  * For the database field, put `db`, and `nextcloud` for the database table and username, and whatever password you set in the docker file as the password. 
  * **During installation, if some kind of PHP Name service error is encountered, we fixed this by changing our docker version from 2 to 3 in the docker-compose file.**

**SFTP on Ubuntu**
* 