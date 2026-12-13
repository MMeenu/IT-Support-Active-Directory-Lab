Active Directory & Security Monitoring PowerShell Cheat Sheet


**1. The PowerShell Discovery Rule (Verb-Noun)**

PowerShell commands always follow a Verb-Noun format using singular nouns (e.g., Get-ADUser, never Get-ADUsers). When in doubt, use these three built-in discovery commands:

**Command				Purpose																		Example**
Get-Command    		Search for commands using * wildcards											Get-Command *ADAccount*
	
Get-Help			View real usage examples for any cmdlet  										Get-Help Unlock-ADAccount -Examples
				
Tab Key				Auto-complete cmdlets and -Parameters											Type Get-ADUser -Id + press Tab
	


**2. User Account Triage & Lifecycle (L1/L2 Support)**


**Task																								Command**
View basic user info  																				Get-ADUser -Identity sjenkins

Check account status (enabled, locked, password)													Get-ADUser -Identity sjenkins -Properties Enabled, LockedOut, PasswordLastSet, LastBadPasswordAttempt
	
List all users in a specific OU																		Get-ADUser -Filter * -SearchBase "OU=HR,OU=Corp,DC=lab,DC=local" | Select-Object Name, SamAccountName, Enabled
	
Find all locked-out accounts																		Search-ADAccount -LockedOut | Select-Object Name, SamAccountName, LockedOut
	
Find all disabled accounts																			Search-ADAccount -AccountDisabled | Select-Object Name, SamAccountName
	
Unlock a locked user account																		Unlock-ADAccount -Identity sjenkins														
	
Enable a disabled user account																		Enable-ADAccount -Identity sjenkins
	
Disable a user account (offboarding/incident)														Disable-ADAccount -Identity sjenkins
	
Force user to change password at next logon															Set-ADUser -Identity sjenkins -ChangePasswordAtLogon $true
	


**3. Security Groups & RBAC Auditing**


Task	Command
List members of a Security Group
	Get-ADGroupMember -Identity SG_HR_Staff | Select-Object Name, SamAccountName
Add a user to a Security Group
	Add-ADGroupMember -Identity SG_HR_Staff -Members sjenkins
Remove a user from a Security Group
	Remove-ADGroupMember -Identity SG_HR_Staff -Members sjenkins
See all groups a specific user belongs to
	Get-ADPrincipalGroupMembership -Identity sjenkins | Select-Object Name


4. Security Event Log Hunting (SOC Monitoring)


Event ID	Meaning	PowerShell Query (DC01)
4740
	Account Locked Out	Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4740} -MaxEvents 5 | Format-List TimeCreated, Message
4725 / 4722
	Account Disabled / Enabled	Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4725,4722} -MaxEvents 5 | Format-List TimeCreated, Id, Message
4625
	Failed Logon Attempt	Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625} -MaxEvents 5 | Format-List TimeCreated, Message
4728 / 4729
	Member Added / Removed from Global Security Group	Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4728,4729} -MaxEvents 5 | Format-List TimeCreated, Id, Message


5. Workstation & Group Policy Verification (CLIENT01)


Task	Command
Force immediate Group Policy refresh
	gpupdate /force
Verify applied GPOs on workstation
	gpresult /r
Check current domain & logged-in user
	whoami and systeminfo | findstr /B /C:"Domain"
Verify DNS resolution to Domain Controller
	nslookup lab.local
Flush local DNS cache
	ipconfig /flushdns
