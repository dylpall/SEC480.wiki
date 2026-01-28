# Milestone 2.1 - Active Directory Setup

## Overview
This milestone builds on Milestone 1 by deploying a Windows Server 2019 Domain Controller, creating a sysprepped baseline image, and configuring Active Directory services via PowerShell from a remote Linux management machine.

---

## Part 1: Windows Server 2019 Baseline Creation

### 1. Prepared Windows Server 2019 ISO
- Located ISO on shared drive: `X:\ISOs\S25\SYS480`
- Uploaded ISO to ESXi datastore
- Verified ISO integrity and accessibility

### 2. Created New Virtual Machine
- Opened ESXi web interface
- Created new VM with specifications:
  - **Name:** (temporary, will rename to dc1)
  - **CPU:** 2 CPU
  - **RAM:** 4GB
  - **HDD:** 90GB
  - **Disk Provisioning:** Thin Provision (IMPORTANT)
  - **Network:** VMNet (temporary, will change to 480-WAN)
- **Disabled** Windows-based virtualization security
- Mounted Windows Server 2019 ISO to virtual CD/DVD drive

### 3. Installed Windows Server 2019
- Powered on VM and booted from ISO
  - If you get a "Press any button to boot from CD / DVD, press any button until you get to a screen that tells you to install, **NOT** boot menu.
- Selected installation option: **Windows Server 2019 Standard - Desktop Experience**
- Proceeded through installation wizard
- **DID NOT set administrator password yet**
<img width="643" height="485" alt="image" src="https://github.com/user-attachments/assets/2f1da3c2-1bee-4cad-b048-2a68661fb024" />
<img width="636" height="481" alt="image" src="https://github.com/user-attachments/assets/e9ca657e-3041-44a7-993a-bade238697ab" />

### 4. Entered Audit Mode (Sysprep Preparation)
- At administrator password prompt screen:
  - Pressed `CTRL+SHIFT+F3` to enter Audit Mode
  - System automatically logged into built-in Administrator account
  - **System Preparation Tool dialog appeared - LEFT IT OPEN, DID NOT INTERACT**
<img width="344" height="266" alt="image" src="https://github.com/user-attachments/assets/539fc167-6683-49e6-ba61-f018577424f9" />

### 5. Configured Basic Settings via sconfig
- Opened PowerShell as Administrator
- Ran command: `sconfig`
- Made the following configurations:
  - **Option 5:** Changed Windows Updates to Manual
  - **Option 9:** Changed timezone to Eastern Time
  - **Option 6:** Selected "Install All Updates"
    - Required active internet connection
    - If no connection: showed "no applicable updates"
<img width="725" height="591" alt="image" src="https://github.com/user-attachments/assets/0da88c0f-9a7f-407c-9b97-d44249fb64d7" />

<img width="436" height="253" alt="image" src="https://github.com/user-attachments/assets/0e00a46e-faf4-4cc0-8029-f8c2bf53fa02" />

### 6. Installed All Windows Updates (CRITICAL STEP)
- Initiated update installation from sconfig
- **Process took multiple reboots:**
  - After each reboot, re-entered sconfig
  - Searched for additional updates (Option 6)
  - Installed all available updates
  - **Repeat until "No updates available" message appeared**
<img width="521" height="272" alt="image" src="https://github.com/user-attachments/assets/b1b25569-5f50-41cd-8451-98a0bd14ac46" />

### 7. Installed VMware Tools
- Right-clicked VM in ESXi host console
- Selected: **Guest OS → Install VMware Tools**
- ISO mounted automatically to VM's virtual CD drive
- Inside Windows VM:
  - Opened mounted drive
  - Ran VMware Tools installer
  - Selected **Typical** installation
  - Completed installation and rebooted
<img width="436" height="203" alt="image" src="https://github.com/user-attachments/assets/251a148e-45eb-4473-9376-5f9d0bee5892" />

I already installed it but normally the box would be clickable.

<img width="503" height="397" alt="image" src="https://github.com/user-attachments/assets/4160a204-65bb-4937-afb3-021c9bdd5f69" />

### 8. Downloaded and Ran Sysprep Script
- After final reboot with all updates and VMware Tools installed
- Downloaded custom sysprep script:
```powershell
  wget https://tinyurl.com/480sysprep -OutFile sysprep-script.ps1
```
- **Executed script line-by-line** (IMPORTANT):
  - Opened script in text editor
  - Ran each command individually in PowerShell
  - **Uncommented any commented lines** before execution
  - Monitored output for errors
### 9. Executed Sysprep Command
- When reached the following command in script:
```powershell
  C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
```
- **Stopped and rebooted system**
- **Troubleshooting:** If popup appeared saying "Sysprep tool is already running":
  - Rebooted system again
  - Manually ran sysprep command again
- **Verification:** Sysprep completed successfully when:
  - System booted to normal Windows login screen (OOBE - Out of Box Experience)
  - Could NO LONGER enter Audit Mode (CTRL+SHIFT+F3 no longer worked)

### 10. Finalized Baseline Image
- Shut down VM completely
- Opened VM settings in ESXi
- **Removed CD/DVD drive** (unmounted ISO)
- Verified VM was powered off
- **Created snapshot named "Base"**
- **CRITICAL:** This clean snapshot is essential for future labs and provisioning

---

## Part 2: Active Directory Domain Controller Configuration

### Pre-Configuration Notes
- **All configuration done remotely via SSH from xubuntu-wan**
- **All commands documented in tech journal**
- **No GUI/RDP used initially** (only PowerShell)

### 11. Initial System Configuration
**From xubuntu-wan, SSH into Windows Server:**
```bash
ssh administrator@
```

**Set Administrator Password:**
```powershell
# Set secure administrator password
net user administrator 
```

**Changed Network Configuration:**
```powershell
# List network adapters
Get-NetAdapter

# Assign static IP configuration
New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 10.0.17.4 -PrefixLength 24 -DefaultGateway 10.0.17.2

# Set DNS to vyos firewall initially
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 10.0.17.2
```

**Renamed Computer to dc1:**
```powershell
# Rename computer before installing AD
Rename-Computer -NewName dc1 -Restart
```

**Moved VM to 480-WAN Network:**
- Shut down VM temporarily
- Changed network adapter from VMNet to 480-WAN in ESXi
- Powered on VM
- Reconnected via SSH: `ssh administrator@10.0.17.4`

### 12. Installed Active Directory Domain Services (ADDS)
```powershell
# Install AD DS role
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

# Import AD DS Deployment module
Import-Module ADDSDeployment

# Create new forest and domain
Install-ADDSForest `
    -DomainName "yourname.local" `
    -DomainNetbiosName "YOURNAME" `
    -InstallDns `
    -Force `
    -SafeModeAdministratorPassword (ConvertTo-SecureString "SafeModePassword" -AsPlainText -Force)

# System will reboot automatically after installation
```

### 13. Configured DNS Services

**Reconnected after reboot:**
```bash
ssh administrator@10.0.17.4
```

**Created DNS A Records:**
```powershell
# Add vcenter A record
Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "yourname.local" -IPv4Address 10.0.17.3

# Add 480-fw A record
Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "yourname.local" -IPv4Address 10.0.17.2

# Add xubuntu-wan A record
Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "yourname.local" -IPv4Address 10.0.17.100

# Add dc1 A record (if not automatically created)
Add-DnsServerResourceRecordA -Name "dc1" -ZoneName "yourname.local" -IPv4Address 10.0.17.4
```

**Created DNS PTR (Reverse Lookup) Records:**
```powershell
# Create reverse lookup zone first
Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ReplicationScope "Forest"

# Add PTR records
Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "vcenter.yourname.local"
Add-DnsServerResourceRecordPtr -Name "2" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "480-fw.yourname.local"
Add-DnsServerResourceRecordPtr -Name "100" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "xubuntu-wan.yourname.local"
Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "dc1.yourname.local"
```

**Verified DNS Configuration:**
```powershell
# Test DNS resolution
Resolve-DnsName vcenter.yourname.local
Resolve-DnsName 480-fw.yourname.local
Resolve-DnsName xubuntu-wan.yourname.local

# Test reverse DNS
Resolve-DnsName 10.0.17.3
Resolve-DnsName 10.0.17.2
```

### 14. Enabled Remote Desktop
```powershell
# Enable Remote Desktop
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0

# Enable firewall rule for RDP
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

# Verify RDP is enabled
Get-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections"
```

### 15. Installed and Configured DHCP Services

**Referenced guide:** [Microsoft DHCP Documentation]

**Installed DHCP Role:**
```powershell
# Install DHCP Server role
Install-WindowsFeature -Name DHCP -IncludeManagementTools

# Add DHCP security groups
netsh dhcp add securitygroups

# Restart DHCP service
Restart-Service DHCPServer
```

**Authorized DHCP Server in AD:**
```powershell
# Authorize DHCP server in Active Directory
Add-DhcpServerInDC -DnsName dc1.yourname.local -IPAddress 10.0.17.4
```

**Created DHCP Scope:**
```powershell
# Create DHCP scope for 10.0.17.101-150
Add-DhcpServerv4Scope `
    -Name "480-WAN-Scope" `
    -StartRange 10.0.17.101 `
    -EndRange 10.0.17.150 `
    -SubnetMask 255.255.255.0 `
    -State Active

# Set DHCP scope options
Set-DhcpServerv4OptionValue `
    -ScopeId 10.0.17.0 `
    -Router 10.0.17.2 `
    -DnsServer 10.0.17.4
```

**Verified DHCP Configuration:**
```powershell
# View DHCP scope details
Get-DhcpServerv4Scope

# View DHCP scope options
Get-DhcpServerv4OptionValue -ScopeId 10.0.17.0
```

### 16. Created Domain Administrator Account
```powershell
# Create domain admin user
New-ADUser `
    -Name "YourName Admin" `
    -GivenName "YourName" `
    -Surname "Admin" `
    -SamAccountName "yourname-adm" `
    -UserPrincipalName "yourname-adm@yourlastname.local" `
    -AccountPassword (ConvertTo-SecureString "SecurePassword123!" -AsPlainText -Force) `
    -Enabled $true `
    -PasswordNeverExpires $true `
    -ChangePasswordAtLogon $false

# Add user to Domain Admins group
Add-ADGroupMember -Identity "Domain Admins" -Members "yourname-adm"

# Verify domain admin membership
Get-ADGroupMember -Identity "Domain Admins"
```

### 17. Final Verification

**Verified AD Installation:**
```powershell
# Check AD Domain Services status
Get-Service NTDS, DNS, Netlogon

# View domain information
Get-ADDomain

# View domain controller information
Get-ADDomainController
```

**Verified DNS Services:**
```powershell
# List all DNS zones
Get-DnsServerZone

# List all A records
Get-DnsServerResourceRecord -ZoneName "yourname.local" -RRType A

# List all PTR records
Get-DnsServerResourceRecord -ZoneName "17.0.10.in-addr.arpa" -RRType Ptr
```

**Verified DHCP Services:**
```powershell
# Check DHCP server status
Get-Service DHCPServer

# View DHCP statistics
Get-DhcpServerv4Statistics
```

---

## Deliverable Video Requirements

### Video Demonstration Must Show:
1. **AD Information and Services from PowerShell:**
```powershell
   # Display domain information
   Get-ADDomain
   
   # Display domain controller info
   Get-ADDomainController
   
   # Show DNS records
   Get-DnsServerResourceRecord -ZoneName "yourname.local"
   Get-DnsServerResourceRecord -ZoneName "17.0.10.in-addr.arpa"
   
   # Show DHCP configuration
   Get-DhcpServerv4Scope
   Get-DhcpServerv4OptionValue
   
   # Show domain admin account
   Get-ADUser -Identity "yourname-adm" -Properties MemberOf
   
   # Verify services running
   Get-Service NTDS, DNS, Netlogon, DHCPServer
```

2. **Documentation Review (Less than 5 minutes):**
   - Quick walkthrough of tech journal entries
   - Highlight key commands used
   - Show chronological diary of work completed

---

## Critical Reminders

### Baseline Snapshot
- **NEVER delete the "Base" snapshot** - needed for future labs
- This clean image will be used for deployment/provisioning exercises
- Can continue using current VM for DC1, but keep snapshot safe

### Network Configuration Summary
- **Hostname:** dc1
- **IP Address:** 10.0.17.4/24
- **Default Gateway:** 10.0.17.2 (480-fw/vyos)
- **DNS Server:** 10.0.17.4 (itself, after AD installation)
- **Network:** 480-WAN

### Service Configuration Summary
- **Domain Name:** yourname.local
- **DHCP Scope:** 10.0.17.101 - 10.0.17.150
- **DHCP Router:** 10.0.17.2
- **DHCP DNS:** 10.0.17.4
- **Domain Admin:** yourname-adm@yourlastname.local

### DNS Records Created
| Type | Name | IP Address |
|------|------|------------|
| A | vcenter.yourname.local | 10.0.17.3 |
| A | 480-fw.yourname.local | 10.0.17.2 |
| A | xubuntu-wan.yourname.local | 10.0.17.100 |
| A | dc1.yourname.local | 10.0.17.4 |
| PTR | 10.0.17.3 | vcenter.yourname.local |
| PTR | 10.0.17.2 | 480-fw.yourname.local |
| PTR | 10.0.17.100 | xubuntu-wan.yourname.local |
| PTR | 10.0.17.4 | dc1.yourname.local |

---

## Troubleshooting Notes

### Common Issues

**Sysprep Errors:**
- If "Sysprep already running" popup appears: Reboot and run sysprep command manually
- If Audit Mode doesn't exit: Verify unattend.xml exists at C:\unattend.xml
- If sysprep fails: Check Windows updates are fully installed

**Network Connectivity:**
- Verify VM is on 480-WAN network in ESXi
- Check firewall (480-fw) allows traffic from 10.0.17.0/24
- Verify gateway (10.0.17.2) is reachable: `Test-NetConnection 10.0.17.2`

**AD Installation Issues:**
- Ensure computer is renamed before installing forest
- Verify DNS is set correctly during installation
- Check SafeMode password meets complexity requirements

**DHCP Not Working:**
- Verify DHCP server is authorized: `Get-DhcpServerInDC`
- Check scope is active: `Get-DhcpServerv4Scope`
- Verify firewall allows DHCP (UDP 67/68)

**DNS Resolution Issues:**
- Clear DNS cache: `Clear-DnsClientCache`
- Restart DNS service: `Restart-Service DNS`
- Check zone creation: `Get-DnsServerZone`

### Useful Verification Commands
```powershell
# Check all AD-related services
Get-Service NTDS, DNS, Netlogon, DHCPServer, W32Time | Select-Object Name, Status

# View domain functional level
(Get-ADDomain).DomainMode
(Get-ADForest).ForestMode

# List all domain controllers
Get-ADDomainController -Filter *

# Check replication status
Get-ADReplicationPartnerMetadata -Target dc1.yourname.local

# View event logs for errors
Get-EventLog -LogName "Directory Service" -Newest 20 -EntryType Error
Get-EventLog -LogName "DNS Server" -Newest 20 -EntryType Error
```

---

## Grading Criteria
- Comprehensive documentation of all PowerShell commands used
- Professional tech journal with chronological diary entries
- Video demonstration showing all AD services working
- Clean baseline snapshot created and preserved
- All DNS, DHCP, and AD services properly configured
- Domain administrator account created and functional