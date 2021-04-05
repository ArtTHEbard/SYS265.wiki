> This page will cover all of the new Powershell knowledge I acquired over the course of this class.

### Setting up Workstation to join domain (Rename, join)
* Rename: `Rename-Computer -NewName "Server044" -DomainCredential Domain01\Admin01 -Restart`
  * -DomainCredentials can be used in a domain, if acting locally, run powershell as admin and delete that flag. 
* Join domain: `Add-Computer -DomainName Domain01 -Restart`
  * Use domain creds when asked. 
### Domain Controls
* List Domain Computers
  * `Get-ADComputer -Filter *`
* List Domain Users
  * `Get-ADUser -filter 'Name -like "name*" -Properties MemberOf`
* List DNS entries
  * `Get-DNSClientServerAddress`
  * `Get-DnsServerResourceRecord -ZoneName domain -ComputerName domaincontroller -RRType A`
  * `Get-dnsServerResourceRecord -ZoneName reversename -ComputerName domaincontroller --RRType PTR`
### Network Test
* `Test-Connection network address -TraceRoute -Hops 3`

### ADDS
* `New-ADOrganizationalUnit` : Create new OU in the ADDS
* `Move-ADObject -Identity "PATH" -TargetPath "PATH" ` : Move OU object
* `Remove-ADOrganizationalUnit -Identity "PATH" -Recursive` : Remove OU Object
  
### Search Event Logs
`* Get-EventLog -LogName  -Source -Message -EntryType -Newest` : Search Event logs