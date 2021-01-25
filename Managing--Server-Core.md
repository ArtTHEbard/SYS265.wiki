> The Commands necessary to configure network infrastructure in Server Core.
### AD
* `Install-WindowsFeature AD-Domain-Services -IncludeManagementToolsFeature AD-Domain-Services -IncludeManagementTools`
* `Install-ADDSForest -DomainName bard.local`