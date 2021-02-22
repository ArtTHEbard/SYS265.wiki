Docker is the program that we are using to run compartmentalization on our Linux box. 

### Docker Installation
* Use the following commands to install and configure Docker on your machine. 
* `sudo apt update`
* `sudo apt install apt-transport-https ca-certificates curl software-properties-common`

* `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

* `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`

* `sudo apt update`

* `apt-cache policy docker-ce`

*  This should be your output form the last command: docker-ce:
  Installed: (none)
  Candidate: 5:19.03.9~3-0~ubuntu-focal
  Version table:
     5:19.03.9~3-0~ubuntu-focal 500
        500 https://download.docker.com/linux/ubuntu focal/stable amd64 Packages
* `sudo apt install docker-ce`

* Check the status of docker `sudo systemctl status docker`

### Install Docker Compose
* Use these commands to install Docker Compose
* `sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

* `sudo chmod +x /usr/local/bin/docker-compose`

* `docker-compose --version`

* This command should show the version number. 

### Docker Commands
* Some typical docker commands are as follows, with some important flags and explanations. 
* `docker run`: Run a command in a new container. If the requested image is not found locally, it will be pulled from online. 
  * -P: Assign random port numbers to installed services, -d: run docker in background. 
* `docker images`: Show list of installed docker images
* `docker ps`: Show running apps

### Creating new docker projects
* Follow the following guide for the syntax of making new docker-compose.yml files:
* https://docs.docker.com/compose/wordpress/
* https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04

### Docker Compose Commands
* `docker-compose up -d`: start the creation of a new docker instance in the background
* `docker-compose pause/unpause`: pause and unpause the execution of a docker project.
* `docker-compose stop`: will stop the execution of the container, but wont destroy any data associated with the container. 
* `docker-compose down`: will remove the containers, networks, and volumes associated with this containerized environment.