> AWS instances use security groups in order to enforce their security rules and protocols.  Multiple instances can be assigned to security groups in order to have the same rules across multiple devices.  You can create or edit groups using the following steps:
* In the instance creation menu, on step 6, you can select an existing security group or make a new one.
* Once the instance is created, navigate to the "Security" tab and select the link for "launch-wizard".  This will take you to the rules section. 
* In this page, you can see your allowed services and ports, and make adjustments. 
* To add a new rule, select "Edit" (Can be inbound or outbound) and fill in the necessary info (service, port, specifically allowed addresses, etc)
* Select "Save"