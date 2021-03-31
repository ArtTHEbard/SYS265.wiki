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
![](https://github.com/ArtTHEbard/SYS265/blob/main/Blank%20Diagram%20(1).png)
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
* Configure your box to be networked with the other machines in the project environment. 
* Configure VSFTPD on the machine
  * `sudo apt-get install vsftpd`
  * `sudo nano /etc/vsftpd.conf`
  * Add the following lines to the file:

![](https://github.com/ArtTHEbard/SYS265/blob/main/code.PNG)

  * Allow FTP through the firewall: `sudo ufw allow from any to any port 20,21,10000:10100 proto tcp`
  * `sudo systemctl restart vsftpd`
  * Configure a new FTP user: `sudo useradd -m ftpuser`, `sudo passwd ftpuser`
  * To ensure functionality, create a new file in the users Home directory: `sudo bash -c "echo FTP TESTING > /home/ftpuser/FTP-TEST"`
* Configure the SSH daemon
  * sudo apt install ssh
  * sudo nano /etc/ssh/sshd_config
  * Add the following lines to the bottom of the file:

![](https://github.com/ArtTHEbard/SYS265/blob/main/code1.PNG)

  * `sudo systemctl restart ssh`
  * Create a new SFTP user: `sudo addgroup sftp`, `sudo useradd -m sftpuser -g sftp`, `sudo passwd sftpuser`, `sudo chmod 700 /home/sftpuser/`
  * Test connectivity to the SFTP server: `sftp sftpuser@127.0.0.1`

**Connecting Nextcloud External Storage**
* Connect to NextCloud on the browser, and log in as the Admin User you created.  Select your user profile in the top right, and click Settings from the dropdown menu.
* Under the Administration Sidebar, select "External Storage".
* Input a name for the folder you would like to map, and select "SFTP" from the "Add Storage" dropdown menu. 
* For the Host field, enter the IP or FQDN of your SFTP server, define the SFTP username on the SFTP server you created in the second field, and use your SFTP username and password to connect to the server.  Under "Available for", select and created Nextcloud users, or leave blank to select all users. 
![SFTP Host Configuration](https://github.com/ArtTHEbard/SYS265/blob/main/sftp.PNG)

* Click the checkmark, and the green check should appear on the left side. 
* The SFTP file share will now be available from the Files tab. 