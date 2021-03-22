> The Commands necessary to configure network infrastructure in Server Core. Server Core can be used to run services ranging from AD, DHCP, DNS, File sharing, Media hosting, and many other services used in a robust network environment. 
### AD
* `Install-WindowsFeature AD-Domain-Services -IncludeManagementToolsFeature AD-Domain-Services -IncludeManagementTools`
* `Install-ADDSForest -DomainName bard.local`

### Networking 
* sconfig is GOAT