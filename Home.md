Here we go! Sam's Tech Journal for SYS265

# Week 1
> Total configuration of my base network environment. Most of the work here was review from SYS255, but review was needed for Windows Server Core. IMportant steps for setting up the Firewall was ensuring that the two interfaces (em0 and em1) were properly assigned to the correct Wan/Lan network. I also learned how to better use powershell in the joining process for domain workstations. Some troubleshooting was Powershell Syntax and figuring out that I needed to not add ".local' when joining my domain. My additional research this week came in the form of researching Powershell commands used for configuration, additional research into the capabilities of Windows Server Core, and a deeper dive into the capabilities of the pfsense operating system using this [link.](https://www.firewallhardware.it/en/pfsense/)
*  [Bard Net Passwords](https://github.com/ArtTHEbard/SYS265/wiki/Passwords)
*  [Bard Net Addresses](https://github.com/ArtTHEbard/SYS265/wiki/BardNet-Addresses)
*  [Using Windows Core](https://github.com/ArtTHEbard/SYS265/wiki/Managing--Server-Core)
* [Powershell](https://github.com/ArtTHEbard/SYS265/wiki/Powershell)
* [Domain Controller Setup](https://github.com/ArtTHEbard/SYS265/wiki/Domain-Controller-Checklist)

# Week 2
> This week consisted of getting network monitoring tools operating on my network, as well as setting up DHCP.  I decided to knock out the DHCP first, to avoid any IP conflicts in the monitoring programs. To do this, I decided to use the Pfsense DHCP function, following these [steps](https://github.com/ArtTHEbard/SYS265/wiki/Setting-up-DHCP).

> AWS is certainly a powerful tool with many perceived uses and advantages in a network environment. For me, the security groups and rules existing outside the individual systems is fantastic, as it allows for management on a much larger scale with a lot less manpower and man hours.  All of the technology AWS is employing is leaning towards wide scale management and deployment, something that more and more businesses are needing today. It certainly will be a good tool to add to the belt. 

> The next job this week was to set up network management services in my environment. The guide on how to set up the service is [here](https://github.com/ArtTHEbard/SYS265/wiki/Setting-up-Network-Management). 

> Some topics this week that warranted further research and refreshing were how to configure remote management on [Windows Server Firewall Rules](https://github.com/ArtTHEbard/SYS265/wiki/Allowing-Remote-Management-on-Windows-Server), some additional research into [using SNMP more effectively](https://pandorafms.com/blog/snmp-monitoring/), and making myself a CentOS configuration [cheatsheet](https://github.com/ArtTHEbard/SYS265/wiki/CentOS-Cheatsheet)

# Week 4
> This week, we dived into the wonderful world of AWS, Amazon's cloud hosting and deployment service.  A couple important things to note here:
* When asked to make your first instance on AWS, select "New Key Pair" from the dropdown menu.  This will generate a .pem file which you should download to your device.  DO NOT LOSE THIS FILE.
* In SSH, use the -i flag to point to the .pem file, this will allow you to connect. 
* [EC2 Firewall and Security Groups](https://github.com/ArtTHEbard/SYS265/wiki/EC2-Firewalling-and-Security-Groups)
> AWS is an incredibly powerful tool for wide scale deployment and management of network environments.  For me, the security groups are the most useful tool so far.  Having firewall rules exist outside of each device allows for much easier management across a lot of devices.  As more and more companies require network infrastructure to survive, AWS is going to be a very useful tool in the belt. 

# Week 5
> This week we began working on Docker. Over the course of this lab, I needed to brush up of a variety of topics, as well as do quite a bit of additional research to be able to use Docker effectively.  Below are the individual guides built from my research:
* [Configuring Ubuntu](https://github.com/ArtTHEbard/SYS265/wiki/Configuring-Ubuntu)
* [Docker Guide](https://github.com/ArtTHEbard/SYS265/wiki/Docker-Configuration-and-Usage.)
> Docker is a very powerful software for running applications in a streamlined and compartmentalized way. While conceptually simple to set up, the configuration files for new projects are a little hard to work with in terms of syntax.  Need to remember NOT to use TAB. That was truly my only holdup in this lab.  Thankfully, Docker has a nice error output method that tells you the syntax error and location. Very nice indeed. 

# Week 6
> This week we worked with GitHub and configured it to hold configuration files for my various devices on Bard Net. I used this Git Repo, which made things a lot easier, as I already had it set up and configured for my account. My previous experience working with Git really helped me here, and the fact that last week's project involved git meant I had git pre-configured on Docker01 and MGMT01. The basics of git usage are covered in my build docs for that project [here.](https://github.com/ArtTHEbard/SYS265/wiki/Docker-Mini-Project-Build-Doc)

> The second half of this week's work was working on a SSH hardening script that would use SSH keys to allow passwordless logins to Docker01.  In order to make this work, I first had to create a key pair on Web01, the device I was using to connect to Docker01.  The following command created the keypair:
* `ssh-keygen -t rsa -C "sys265"`
> I pushed the public key to my GitHub, so that I could pull it down easily onto Docker01 and use it to configure the SSH connection.  In order to get a passwordless user for SSH logins, I had to follow a very specific series of steps, including creating .ssh directories and copying my key from the GitHub to the new user. To make things easy, I wrote a small bash script that did all of this automatically, which can be found [here.](https://github.com/ArtTHEbard/SYS265/blob/main/linux/centos7/secure-ssh.sh)

> The biggest issue this week was SYNTAX. ALWAYS CHECK YOUR SYNTAX. ALWAYS

# Week 7
> This week we dived into Ansible, a useful tool for remote configuration and automation.  For this weeks documentation, I have written a few short guides for the different steps I took to complete the lab.  Firstly, I have to prepare my controller VM to act as an Ansible control station and my two ansible vms to act as remote servers. That guide can be found [here](https://github.com/ArtTHEbard/SYS265/wiki/Configuring-my-Ansible-VMs).  

> The next step of my journey was to configure and use Ansible and Ansible playbooks.  INformation of that and the playbooks I used can be found [here](https://github.com/ArtTHEbard/SYS265/wiki/Using-Ansible). 

> I ran into a few troubleshooting steps this week, but most of them were related to syntax errors.  One thing I had to do was preinstall Chocolatey on my Windows machines, as the files being auto installed by Ansible did not seem to be working properly. 

# Week 8
> This week we worked with a new CentOS service, Cockpit.  Over the course of this lab, I ran into a few various issues and had to do a bit of additional research, particularly in relations to the nmcli command and getting my networking correct.  These issues and how I addressed them will be covered in the individual topic pages. I was able to use my pre-existing [CentOS Cheatsheet](https://github.com/ArtTHEbard/SYS265/wiki/CentOS-Cheatsheet) to quickly and easily reconfigure my ansible2 box for the purposes of this lab. 

> Part of this configuration included the use of [nmcli](https://github.com/ArtTHEbard/SYS265/wiki/Using-NMCLI), which took some perfection. After my box was configured, I followed these [steps](https://github.com/ArtTHEbard/SYS265/wiki/Cockpit) to configure Cockpit on my box and get it functional.

> In order to complete todays lab, I needed to do additional research to refine my CentOS guide and add additional instructions for properly configuring networking.  Those changes are reflected in my CentOS Cheatsheet page.  I also did additional research into the various other tasks Cockpit could complete on the managed devices.  I found that I was able to control my firewall, add users, view error logs from various services, and control SELinux.  I also researched if Cockpit was compatible with Windows, but unfortunately, it is not natively supported. 

# Week 9
> This week we tackled DFS, which allows for file sharing and remote file management.  I was able to do this by installing Windows Server roles on two new Server Core boxes and my MGMT box. The details of my install steps are [here.](https://github.com/ArtTHEbard/SYS265/wiki/Creating-File-Shares) I had one BIG issue with this lab, in which DFS refused to allow Namespaces to be created. This was because my DNS entry for MGMT01 was flawed so that the auto fill value dropped the last few values of the machine name. 

# Week 11
> This week we worked with AD and GPO through powershell.  Adding to the list of applications powershell can have in my environment and enhancing automation purposes. I didn't have any issues working through this lab, as Microsoft has excellent documentation for Powershell commands. I have appended these new commands used to the end of my existing [[Powershell]] page for easy use. 
# Articles
* [[CentOS Cheatsheet]]
* [[Configuring-Ubuntu]]
* [[Allowing-Remote-Management-on-Windows-Server]]
* [[BardNet-Addresses]]
* [[Cockpit]]
* [[Configuring-my-Ansible-VMs]]
* [[Docker-Configuration-and-Usage.]]
* [[Domain-Controller-Checklist]]
* [[EC2-Firewalling-and-Security-Groups]]
* [[Managing--Server-Core]]
* [[Powershell]]
* [[Setting-up-DHCP]]
* [[Setting-up-Network-Management]]
* [[Using-Ansible]]
* [[Using-NMCLI]]
* [[Creating File Shares]]

# Project Docs
[[Docker-Mini-Project-Build-Doc]]