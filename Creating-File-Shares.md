> Using Windows Server to manage Server Cores, Install the **FILE SERVER** Role on the box. 
* In the Computer Management window, under the Shared Folders menu, select the Shares folder to create new shares. 
* Add the DFS Management Tool feature, the DFS Namespace and Replication to the Management machine. 

### Create Namespace
* In the DFS Manager, Create a new namespace, using the controller box as the Namespace server. 
* Configure permissions how you need in your environment. 
* Once the Namespace is created, create a new folder. 
* Choose your target remote folders for Replication
* You will be prompted to create a replication group.  Choose a primary member to be the base for the replication.
* Choose full mesh for topography. 
