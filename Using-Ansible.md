* Once my hosts were configured, I could begin using Ansible to set up automation. 
* On my controller-samjohnson VM, I created the following file structure:
  * /home/deployer/ansible/roles
* In the /ansible directory, I created an inventory.txt file, in which I added the names of my various hosts.  
  * **NOTE: CONFIGURE DNS IN ORDER TO LIST DNS NAMES IN INVENTORY.TXT**
* To test connectivity to the hosts, I ran the following ping test command: 
  * ansible all -m ping -i inventory.txt
  * This should give an output free of errors. 
  * This command format can be used for other commands as well, replacing ping. 
* In the Inventory.txt file, groups can be created using the format: [groupname] above the hosts belonging to that group. 
* Ansible-Galaxy is an online hub of Ansible projects.  Projects can be installed using the ansible-galaxy install command. 
* The Ansible playbooks and configuration files I created can be found [here.](https://github.com/ArtTHEbard/SYS265/tree/main/ansible)
* One an Ansible playbook is completed, it can be ran using the following command:
  * ansible-playbook -i inventory.txt roles/configfile.yml
