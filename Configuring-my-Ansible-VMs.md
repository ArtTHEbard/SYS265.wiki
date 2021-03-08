* My first step for setting up my Ansible VMS, was to network them and create new sudo users.  Specifically, I needed to get a sudo user named "deployer" an all my VMs with the same password. 
* Once my VMs were configured, I installed Ansible using the command:
  * sudo apt install ansible sshpass python3-paramiko
* Once installed, I created a file in the /etc/sudoers.d/ folder of my three VMs called sys265, in which I wrote the following line:
  * deployer     ALL=(ALL)     NOPASSWD: ALL
  * This allowed for passwordless elevation to sudo for the user. 
* The next important step was to create an RSA key pair using the same command from last week.
  * I set a time limit on the key so that I would need to enter my SSH password once every 4 hours
    * ssh-add -t 14400
  * I then had to use the ssh-copy-id command to add the public key to the deployer accounts on the other Vms
    * ssh-copy-id -i ~/.ssh/mykey user@host
  * Once this was done, I could ssh into my two ansible hosts without a password. 