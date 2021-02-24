## Gitea
> For my mini project involving Docker, I decided to use Docker to deploy Gitea into my network environment.  Gitea is a lightweight self-hosted Git service. My thought process for this project was for long term usage in my environment, as I could store code and scripts locally within the LAN rather than having to access my exterior GitHub account.

### Build
> I configured and deployed the Gitea service using Docker on my docker01-samjohnson Ubuntu box, accessed using SSH on MGMT01-samjohnson.  Docker was already installed (see [my Docker guide here](https://github.com/ArtTHEbard/SYS265/wiki/Docker-Configuration-and-Usage.)), so my first step was to create a new file directory, /gitea.  

![Created Directory](https://github.com/ArtTHEbard/SYS265/blob/main/git1.PNG)

> Next, I configured the docker-compose.yml file within this new directory.  Within this file, I call for the creation of the Docker app utilizing the Gitea Web service on the front, supported by a POSTGRES database on the backend.  The following shows my configuration for the docker-compose.yml:

![Docker-compose.yml](https://github.com/ArtTHEbard/SYS265/blob/main/git4.PNG)

> After the configuration file is finished, I used the command `docker-compose up`

* **NOTE**: An error might occur saying that the TCP bind for a specific port is already in use. If this is the case, try to change the ports in the configuration file to use other ports.

> The Docker app should now be up and running, noted by the command line output.  On MGMT01, I browsed to Docker01-samjohnson using port 3000, and used the GUI to continue the Gitea setup.

![](https://github.com/ArtTHEbard/SYS265/blob/main/git3.PNG)

> I selected Register in order to finish installing Gitea onto my box.  I selected POSTGRE from the dropdown menu of available database types, and filled in the following info based on my config file:
* Host: db:5432
* User: gitea
* Password: gitea
* Name: gitea

> I changed the Site name to reflect my network, Bard Net, and finalized the install. Creating new users was as easy as selecting the Register button again, and filling out the necessary information. 

### Using Gitea
> To create a new Repository, use the "+" icon and select Repository, then fill out the necessary fields.  Gitea works almost exactly like GitHub, so most of the functions were easy for me to figure out. 

> On MGMT01, I downloaded Git from their official website.  After installing, I launched the GIT CMD program. First I configured my GIT profile:
* git config --global user.email EMAIL
* git config --global user.name "NAME"

> After that, I used the command line on MGMT01 to create and push a test .txt file.  My efforts were successful. 
* git clone http://10.0.5.12:3000/Bard_Net/Bard-Net-Scripts.git
* cd Bard-Net-Scripts
* echo Test Script > scripts.txt
* git add script.txt
* git commit -m "Commit Test"
* git push

> After entering my Gitea accounts username and password, the push was successful. 
![](https://github.com/ArtTHEbard/SYS265/blob/main/git5.PNG)