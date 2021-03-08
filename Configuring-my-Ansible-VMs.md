### Linux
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

### Windows
* For my Windows VM, my first step was to ensure that SSH was running on the device. Once verified, I used the following two commands in Powershell to set Powershell to be the main Ansible shell environment: 
  * Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
  * New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
* After this, I was able to SSH in to my windows machine, and add it to my Ansible inventory file. 
* If working with a WIndows machine and you receive a "using a SSH password instead of key" error, create a new file in the /ansible directory on the controller vm called "ansible.cfg" and place the following code into it:
  * [defaults]
  * host_key_checking = false
* Installing applications with win_chocolatey required me to pre-install chocolatey on the Windows machines, them create a playbook with similar syntax to [this.](https://github.com/ArtTHEbard/SYS265/blob/main/ansible/windows_software.yml)
