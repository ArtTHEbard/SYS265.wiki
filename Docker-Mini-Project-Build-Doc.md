## Gitea
> For my mini project involving Docker, I decided to use Docker to deploy Gitea into my network environment.  Gitea is a lightweight self-hosted Git service. My thought process for this project was for long term usage in my environment, as I could store code and scripts locally within the LAN rather than having to access my exterior GitHub account.

### Build
> I configured and deployed the Gitea service using Docker on my docker01-samjohnson Ubuntu box, accessed using SSH on MGMT01-samjohnson.  Docker was already installed (see [my Docker guide here](https://github.com/ArtTHEbard/SYS265/wiki/Docker-Configuration-and-Usage.)), so my first step was to create a new file directory, /gitea.  

![Created Directory](https://imgur.com/1CAz2lt)

> Next, I configured the docker-compose.yml file within this new directory.  Within this file, I call for the creation of the Docker app utilizing the Gitea Web service on the front, supported by a MariaDB database on the backend.  The following shows my configuration for the docker-compose.yml:

![Docker-compose.yml](https://imgur.com/a/c0U8QP2)
