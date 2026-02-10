# Milestone 4 - PowerCLI and Linked Clones

## Overview
This milestone introduces PowerCLI (PowerShell for VMware) automation and teaches you to create base VMs and linked clones. You'll extract clean baseline snapshots from your existing VMs (dc1, xubuntu, vyos) and create a new Ubuntu Server base VM, then use PowerCLI to rapidly deploy linked clones.

---

## 📋 Quick Reference

**Platform:** xubuntu-wan (management workstation)  
**Tools:** PowerShell Core, PowerCLI, Ansible dependencies  
**Goal:** Create base VMs and deploy linked clones via automation  
**Time Estimate:** 3-4 hours  

---

## ✅ Pre-Milestone Checklist

Before you start, verify:
- [ ] xubuntu-wan powered on and accessible
- [ ] vCenter operational with SSO configured
- [ ] dc1 has "Base" snapshot from Milestone 2.1
- [ ] 480-fw (vyos) is running
- [ ] DHCP configured on dc1 (10.0.17.101-150)
- [ ] Internet connectivity from xubuntu-wan

---

## 🎯 Objectives

By the end of this milestone, you will:
1. Install PowerShell Core and PowerCLI on Linux
2. Connect to vCenter using PowerCLI
3. Extract base VMs from existing snapshots (dc1, xubuntu, vyos)
4. Create a new Ubuntu Server base VM from scratch
5. Deploy linked clones using PowerCLI automation
6. Verify linked clones receive DHCP addresses

---

## Part 1: PowerShell and PowerCLI Installation (Milestone 4.2)

### 1. Prepared xubuntu-wan for PowerCLI Installation

**What you're doing:** Installing dependencies needed for PowerShell and PowerCLI on Ubuntu

**From xubuntu-wan terminal:**

#### Updated System Packages
```bash
# Update package lists
sudo apt update

# Upgrade existing packages
sudo apt upgrade -y
```

#### Installed Required Dependencies
**Reference:** https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies
```bash
# Install PowerShell prerequisites
sudo apt install -y wget apt-transport-https software-properties-common

# Install additional dependencies for Ansible (future use)
sudo apt install -y python3 python3-pip python3-dev

# Install git (if not already present)
sudo apt install -y git

# Install .NET runtime dependencies
sudo apt install -y libc6 libgcc1 libgssapi-krb5-2 libicu70 libssl3 libstdc++6 zlib1g
```

---

### 2. Installed PowerShell Core on Ubuntu

**What you're doing:** Installing Microsoft PowerShell on Linux

#### Downloaded Microsoft Repository Configuration
```bash
# Download Microsoft GPG key
wget -q https://packages.microsoft.com/config/ubuntu/$(lsb_release -rs)/packages-microsoft-prod.deb

# Install the repository configuration
sudo dpkg -i packages-microsoft-prod.deb

# Update apt after adding Microsoft repository
sudo apt update
```

#### Installed PowerShell
```bash
# Install PowerShell
sudo apt install -y powershell

# Verify installation
pwsh --version

# Expected output: PowerShell 7.X.X
```

#### Launched PowerShell
```bash
# Start PowerShell
pwsh

# You should see PowerShell prompt:
PS /home/user>
```

**Verified PowerShell working:**
```powershell
# Test basic PowerShell command
Get-Date

# Check PowerShell version
$PSVersionTable

# Exit PowerShell (to continue with installation)
exit
```

---

### 3. Installed PowerCLI Module

**What you're doing:** Installing VMware PowerCLI module for vCenter automation

**Launch PowerShell:**
```bash
pwsh
```

**Inside PowerShell:**

#### Set Execution Policy (if needed)
```powershell
# Allow script execution
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# When prompted, type: Y (Yes)
```

#### Installed PowerCLI
```powershell
# Install VMware PowerCLI module from PowerShell Gallery
Install-Module -Name VMware.PowerCLI -Scope CurrentUser -Force

# This may take several minutes to download and install
```

**Expected output:**
```
Installing module 'VMware.PowerCLI'
...
Successfully installed module 'VMware.PowerCLI'
```

#### Verified PowerCLI Installation
```powershell
# List installed PowerCLI modules
Get-Module -ListAvailable VMware*

# Expected output shows multiple VMware modules:
# VMware.VimAutomation.Core
# VMware.VimAutomation.Common
# etc.
```

#### Configured PowerCLI Settings
```powershell
# Disable certificate warnings (for lab environment)
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore -Confirm:$false

# Disable participation in CEIP (Customer Experience Improvement Program)
Set-PowerCLIConfiguration -ParticipateInCEIP $false -Confirm:$false

# Verify configuration
Get-PowerCLIConfiguration
```

---

### 4. Connected to vCenter Using PowerCLI

**What you're doing:** Establishing connection to vCenter for automation

**In PowerShell session:**

#### Connected to vCenter
```powershell
# Connect to vCenter server
Connect-VIServer -Server vcenter.yourname.local -User yourname-adm@yourname.local

# When prompted, enter your domain admin password
```

**Expected output:**
```
Name                           Port  User
----                           ----  ----
vcenter.yourname.local         443   yourname-adm@yourname.local
```

**Alternative connection method with credential prompt:**
```powershell
# This will prompt for username and password in GUI dialog
Connect-VIServer -Server vcenter.yourname.local
```

#### Verified Connection
```powershell
# List all VMs in your environment
Get-VM

# Expected output: List of your VMs (dc1, xubuntu-wan, 480-fw, etc.)

# Check connection status
$global:DefaultVIServer

# View datacenter
Get-Datacenter
```

---

## Part 2: Extracting Base VMs from Snapshots

### 5. Understanding Base VM Extraction

**What you're doing:** Creating clean, reusable base VMs from existing snapshots

**Concept:**
- Your existing VMs (dc1, xubuntu-wan, vyos) have been customized with specific configurations
- You have snapshots of their "clean" state (e.g., dc1 "Base" snapshot)
- Extraction creates a new VM from the snapshot, leaving original VM untouched
- These base VMs will be used as templates for rapid deployment

**Reference:** https://greenmountaincyber.com/docs/topics/vmware/powercli/extracting-snapshots

---

### 6. Extracted dc1 Base VM (Windows Server 2019)

**What you're doing:** Creating a clean Windows Server 2019 base VM from dc1's snapshot

**In PowerShell:**

#### Located the Base Snapshot
```powershell
# Get dc1 VM object
$sourceVM = Get-VM -Name "dc1"

# View all snapshots for dc1
Get-Snapshot -VM $sourceVM

# Get specific "Base" snapshot
$baseSnapshot = Get-Snapshot -VM $sourceVM -Name "Base"

# Verify snapshot found
$baseSnapshot
```

**Expected output:**
```
Name          Created              SizeGB PowerState
----          -------              ------ ----------
Base          1/21/2026 2:30 PM    XX.XX  PoweredOff
```

#### Created New VM from Snapshot
```powershell
# Create new VM named "server2019-base" from the Base snapshot
New-VM -Name "server2019-base" -VM $sourceVM -LinkedClone -ReferenceSnapshot $baseSnapshot -ResourcePool (Get-ResourcePool) -Datastore (Get-Datastore)[0]
```

**Alternative with specific datastore:**
```powershell
# If you have multiple datastores, specify which one:
$datastore = Get-Datastore -Name "datastore2"  # or your specific datastore name

New-VM -Name "server2019-base" `
    -VM $sourceVM `
    -LinkedClone `
    -ReferenceSnapshot $baseSnapshot `
    -ResourcePool (Get-ResourcePool) `
    -Datastore $datastore
```

**Expected output:**
```
Name                 PowerState Num CPUs MemoryGB
----                 ---------- -------- --------
server2019-base      PoweredOff 2        4.000
```

#### Converted Linked Clone to Full Clone
```powershell
# Get the newly created VM
$linkedVM = Get-VM -Name "server2019-base"

# Convert from linked clone to independent VM
Set-VM -VM $linkedVM -Confirm:$false

# Note: This process may take time as it consolidates disks
```

**Better approach - Create full clone directly:**
```powershell
# Create full clone (not linked) from snapshot
New-VM -Name "server2019-base" `
    -VM $sourceVM `
    -ReferenceSnapshot $baseSnapshot `
    -ResourcePool (Get-ResourcePool) `
    -Datastore (Get-Datastore)[0]
```

#### Verified Base VM Created
```powershell
# Check new VM exists
Get-VM -Name "server2019-base"

# View VM details
Get-VM -Name "server2019-base" | Select Name, PowerState, NumCpu, MemoryGB, UsedSpaceGB
```

**Important:** Do NOT power on this base VM - it should remain a clean template!

---

### 7. Extracted xubuntu Base VM

**What you're doing:** Creating a clean Xubuntu base VM from your existing xubuntu-wan

**First, create snapshot of xubuntu-wan if not already done:**
```powershell
# Create snapshot of current xubuntu-wan state
New-Snapshot -VM (Get-VM -Name "xubuntu-wan") -Name "Base" -Description "Clean Xubuntu baseline"
```

**Extract base VM from snapshot:**
```powershell
# Get xubuntu-wan VM
$xubuntuVM = Get-VM -Name "xubuntu-wan"

# Get the Base snapshot
$xubuntuSnapshot = Get-Snapshot -VM $xubuntuVM -Name "Base"

# Create new base VM from snapshot
New-VM -Name "xubuntu-base" `
    -VM $xubuntuVM `
    -ReferenceSnapshot $xubuntuSnapshot `
    -ResourcePool (Get-ResourcePool) `
    -Datastore (Get-Datastore)[0]

# Verify creation
Get-VM -Name "xubuntu-base"
```

**Alternative - if you want to use current state:**
```powershell
# Clone current xubuntu-wan to base (without snapshot)
New-VM -Name "xubuntu-base" `
    -VM (Get-VM -Name "xubuntu-wan") `
    -ResourcePool (Get-ResourcePool) `
    -Datastore (Get-Datastore)[0]
```

---

### 8. Extracted vyos Base VM

**What you're doing:** Creating a clean vyos firewall base VM

**Create snapshot of 480-fw first:**
```powershell
# Create snapshot of 480-fw (vyos)
New-Snapshot -VM (Get-VM -Name "480-fw") -Name "Base" -Description "Clean vyos baseline"
```

**Extract base VM:**
```powershell
# Get 480-fw VM
$vyosVM = Get-VM -Name "480-fw"

# Get the Base snapshot
$vyosSnapshot = Get-Snapshot -VM $vyosVM -Name "Base"

# Create new base VM from snapshot
New-VM -Name "vyos-base" `
    -VM $vyosVM `
    -ReferenceSnapshot $vyosSnapshot `
    -ResourcePool (Get-ResourcePool) `
    -Datastore (Get-Datastore)[0]

# Verify creation
Get-VM -Name "vyos-base"
```

---

### 9. Verified All Base VMs Extracted

**Check all base VMs created:**
```powershell
# List all base VMs
Get-VM | Where-Object {$_.Name -like "*-base"}

# Expected output:
# server2019-base
# xubuntu-base
# vyos-base

# View detailed information
Get-VM | Where-Object {$_.Name -like "*-base"} | Select Name, PowerState, NumCpu, MemoryGB, UsedSpaceGB | Format-Table -AutoSize
```

**Document extraction code:**
```powershell
# Save your extraction script for documentation
$extractionScript = @"
# Extract dc1 base
`$dc1VM = Get-VM -Name "dc1"
`$dc1Snap = Get-Snapshot -VM `$dc1VM -Name "Base"
New-VM -Name "server2019-base" -VM `$dc1VM -ReferenceSnapshot `$dc1Snap -ResourcePool (Get-ResourcePool) -Datastore (Get-Datastore)[0]

# Extract xubuntu base
`$xubuntuVM = Get-VM -Name "xubuntu-wan"
`$xubuntuSnap = Get-Snapshot -VM `$xubuntuVM -Name "Base"
New-VM -Name "xubuntu-base" -VM `$xubuntuVM -ReferenceSnapshot `$xubuntuSnap -ResourcePool (Get-ResourcePool) -Datastore (Get-Datastore)[0]

# Extract vyos base
`$vyosVM = Get-VM -Name "480-fw"
`$vyosSnap = Get-Snapshot -VM `$vyosVM -Name "Base"
New-VM -Name "vyos-base" -VM `$vyosVM -ReferenceSnapshot `$vyosSnap -ResourcePool (Get-ResourcePool) -Datastore (Get-Datastore)[0]
"@

# Save to file
$extractionScript | Out-File -FilePath ~/extraction-script.ps1
```

---

## Part 3: Creating Ubuntu Server Base VM (Milestone 4.3)

### 10. Created New Ubuntu Server Base VM

**What you're doing:** Building a fresh Ubuntu Server base VM from ISO

**Reference:** https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server

#### Downloaded Ubuntu Server ISO

**From xubuntu-wan terminal (outside PowerShell):**
```bash
# Navigate to a suitable directory
cd ~/Downloads

# Download Ubuntu Server 22.04 LTS (or latest LTS)
wget https://releases.ubuntu.com/22.04/ubuntu-22.04.X-live-server-amd64.iso

# Verify download
ls -lh ubuntu-*.iso
```

#### Uploaded ISO to vCenter Datastore

**Two methods:**

**Method 1: Using vSphere Client**
- Logged into vSphere Client (https://vcenter.yourname.local/ui)
- Navigated to datastore browser
- Created folder: `ISOs` (if not exists)
- Uploaded ubuntu-22.04.X-live-server-amd64.iso to ISOs folder

**Method 2: Using PowerCLI**
```powershell
# In PowerShell session
$datastore = Get-Datastore | Select-Object -First 1
$isoPath = "~/Downloads/ubuntu-22.04.X-live-server-amd64.iso"

# Copy ISO to datastore
Copy-DatastoreItem -Item $isoPath -Destination "vmstore:\$($datastore.Name)\ISOs\" -Force
```

#### Created VM for Ubuntu Server

**Using PowerCLI:**
```powershell
# Define VM parameters
$vmName = "ubuntu-server-base"
$datastore = Get-Datastore | Select-Object -First 1
$vmHost = Get-VMHost
$network = Get-VirtualPortGroup -Name "480-WAN"

# Create new VM
$newVM = New-VM -Name $vmName `
    -VMHost $vmHost `
    -Datastore $datastore `
    -DiskGB 20 `
    -DiskStorageFormat Thin `
    -MemoryGB 2 `
    -NumCpu 2 `
    -NetworkName $network.Name `
    -GuestId ubuntu64Guest

# Add CD/DVD drive with Ubuntu ISO
$cdDrive = Get-CDDrive -VM $newVM
$isoPath = "[" + $datastore.Name + "] ISOs/ubuntu-22.04.X-live-server-amd64.iso"
Set-CDDrive -CD $cdDrive -IsoPath $isoPath -StartConnected $true -Confirm:$false

# Verify VM created
Get-VM -Name $vmName | Select Name, PowerState, NumCpu, MemoryGB, UsedSpaceGB
```

---

### 11. Installed Ubuntu Server

**Started VM installation:**
```powershell
# Power on VM
Start-VM -VM "ubuntu-server-base"

# Open console
Open-VMConsoleWindow -VM "ubuntu-server-base"
```

**Or use vSphere Client web console:**
- Right-click VM → Open Console

#### Installation Steps

**In Ubuntu Server installer:**

1. **Language Selection**
   - Selected: English

2. **Installer Update**
   - Selected: Continue without updating (or update if time permits)

3. **Keyboard Configuration**
   - Layout: English (US)
   - Variant: English (US)

4. **Network Configuration**
   - Connection: **DHCP** (480-WAN network)
   - Should receive IP in 10.0.17.101-150 range
   - Verified IP assignment shown

5. **Proxy Configuration**
   - Left blank (no proxy)

6. **Mirror Configuration**
   - Used default Ubuntu archive mirror

7. **Storage Configuration**
   - Selected: **Use entire disk**
   - Selected disk: Virtual disk (20GB)
   - Storage layout: LVM (default)
   - Reviewed storage summary
   - Confirmed destructive action

8. **Profile Setup**
   - **Your name:** deployer
   - **Server name:** ubuntu-server-base
   - **Username:** deployer
   - **Password:** [Choose secure password - DOCUMENT IT]
   - **Confirm password:** [Same password]

9. **SSH Setup**
   - **Checked:** Install OpenSSH server
   - Import SSH identity: No (skip)

10. **Featured Server Snaps**
    - Skipped all (none selected)

11. **Installation Progress**
    - Waited for installation to complete (~10-15 minutes)
    - Installation completed successfully

12. **Reboot**
    - Selected: Reboot Now
    - Removed installation medium (VM handles automatically)

---

### 12. Configured Ubuntu Server Base

**After reboot, logged in:**
- Username: deployer
- Password: [your password]

#### Updated System
```bash
# Update package lists
sudo apt update

# Upgrade all packages
sudo apt upgrade -y

# Install useful tools
sudo apt install -y open-vm-tools net-tools curl wget vim git
```

#### Verified Network Configuration
```bash
# Check IP address
ip addr show

# Should show DHCP address on ens160 (or similar): 10.0.17.1XX

# Test connectivity
ping -c 4 8.8.8.8
ping -c 4 vcenter.yourname.local
```

#### Cleaned Up for Base Image
```bash
# Clear bash history
history -c
cat /dev/null > ~/.bash_history

# Clear system logs (optional for base image)
sudo truncate -s 0 /var/log/*.log

# Remove cloud-init artifacts if present
sudo cloud-init clean --logs
```

#### Shut Down VM
```bash
# Shutdown the VM
sudo shutdown -h now
```

---

### 13. Created Snapshot of Ubuntu Server Base

**From PowerShell:**
```powershell
# Create snapshot of clean Ubuntu Server installation
New-Snapshot -VM "ubuntu-server-base" `
    -Name "Base" `
    -Description "Clean Ubuntu Server 22.04 LTS installation"

# Verify snapshot created
Get-Snapshot -VM "ubuntu-server-base"
```

---

## Part 4: Creating Linked Clones

### 14. Understanding Linked Clones

**What are linked clones?**
- Virtual machines that share virtual disks with a parent VM
- Save massive amounts of storage space
- Deploy much faster than full clones
- Perfect for lab environments and testing

**Benefits:**
- **Storage efficient:** Multiple VMs share base disk
- **Fast deployment:** Seconds instead of minutes
- **Easy management:** Update base, redeploy clones

**Parent VM requirements:**
- Must have at least one snapshot
- Should be powered off
- Snapshot becomes the "point in time" for clones

---

### 15. Created PowerCLI Script for Linked Clones

**What you're doing:** Automating linked clone deployment

**Created deployment script:**
```powershell
# Open text editor to create script
nano ~/deploy-linked-clone.ps1
```

**Script content:**
```powershell
#!/usr/bin/env pwsh
# deploy-linked-clone.ps1
# Script to deploy linked clones from base VMs

param(
    [Parameter(Mandatory=$true)]
    [string]$BaseName,
    
    [Parameter(Mandatory=$true)]
    [string]$CloneName,
    
    [string]$SnapshotName = "Base",
    [string]$Network = "480-WAN"
)

# Connect to vCenter if not already connected
if (-not $global:DefaultVIServer) {
    Write-Host "Not connected to vCenter. Please run Connect-VIServer first." -ForegroundColor Red
    exit 1
}

Write-Host "Deploying linked clone: $CloneName from $BaseName" -ForegroundColor Green

try {
    # Get base VM
    $baseVM = Get-VM -Name $BaseName -ErrorAction Stop
    Write-Host "Found base VM: $BaseName" -ForegroundColor Cyan
    
    # Get snapshot
    $snapshot = Get-Snapshot -VM $baseVM -Name $SnapshotName -ErrorAction Stop
    Write-Host "Found snapshot: $SnapshotName" -ForegroundColor Cyan
    
    # Get network
    $portGroup = Get-VirtualPortGroup -Name $Network -ErrorAction Stop
    
    # Create linked clone
    Write-Host "Creating linked clone..." -ForegroundColor Yellow
    $clone = New-VM -Name $CloneName `
        -VM $baseVM `
        -LinkedClone `
        -ReferenceSnapshot $snapshot `
        -ResourcePool (Get-ResourcePool) `
        -Datastore (Get-Datastore)[0] `
        -ErrorAction Stop
    
    # Set network adapter
    Get-NetworkAdapter -VM $clone | Set-NetworkAdapter -NetworkName $Network -Confirm:$false
    
    Write-Host "Linked clone created successfully!" -ForegroundColor Green
    
    # Power on the clone
    Write-Host "Powering on $CloneName..." -ForegroundColor Yellow
    Start-VM -VM $clone -Confirm:$false
    
    Write-Host "Deployment complete!" -ForegroundColor Green
    Get-VM -Name $CloneName | Select Name, PowerState, MemoryGB, NumCpu
    
} catch {
    Write-Host "Error deploying linked clone: $_" -ForegroundColor Red
    exit 1
}
```

**Save and exit:** CTRL+O, Enter, CTRL+X

**Make script executable:**
```bash
chmod +x ~/deploy-linked-clone.ps1
```

---

### 16. Deployed Ubuntu Server Linked Clone

**What you're doing:** Creating a linked clone of Ubuntu Server

**In PowerShell:**
```powershell
# Deploy Ubuntu linked clone
./deploy-linked-clone.ps1 -BaseName "ubuntu-server-base" -CloneName "ubuntu-01"
```

**Alternative - manual deployment:**
```powershell
# Get Ubuntu base VM and snapshot
$ubuntuBase = Get-VM -Name "ubuntu-server-base"
$ubuntuSnap = Get-Snapshot -VM $ubuntuBase -Name "Base"

# Create linked clone
New-VM -Name "ubuntu-01" `
    -VM $ubuntuBase `
    -LinkedClone `
    -ReferenceSnapshot $ubuntuSnap `
    -ResourcePool (Get-ResourcePool) `
    -Datastore (Get-Datastore)[0]

# Set network to 480-WAN
Get-NetworkAdapter -VM "ubuntu-01" | Set-NetworkAdapter -NetworkName "480-WAN" -Confirm:$false

# Power on
Start-VM -VM "ubuntu-01"
```

**Verified deployment:**
```powershell
# Check VM status
Get-VM -Name "ubuntu-01"

# View network adapter details
Get-NetworkAdapter -VM "ubuntu-01" | Select Parent, NetworkName, Type, MacAddress
```

---

### 17. Deployed vyos Linked Clone

**What you're doing:** Creating a linked clone of vyos firewall
```powershell
# Deploy vyos linked clone
./deploy-linked-clone.ps1 -BaseName "vyos-base" -CloneName "vyos-01"
```

**Or manually:**
```powershell
$vyosBase = Get-VM -Name "vyos-base"
$vyosSnap = Get-Snapshot -VM $vyosBase -Name "Base"

New-VM -Name "vyos-01" `
    -VM $vyosBase `
    -LinkedClone `
    -ReferenceSnapshot $vyosSnap `
    -ResourcePool (Get-ResourcePool) `
    -Datastore (Get-Datastore)[0]

Get-NetworkAdapter -VM "vyos-01" | Set-NetworkAdapter -NetworkName "480-WAN" -Confirm:$false
Start-VM -VM "vyos-01"
```

---

### 18. Deployed Windows Server Linked Clone

**What you're doing:** Creating a linked clone of Windows Server 2019
```powershell
# Deploy Windows Server linked clone
./deploy-linked-clone.ps1 -BaseName "server2019-base" -CloneName "dc-02"
```

**Or manually:**
```powershell
$serverBase = Get-VM -Name "server2019-base"
$serverSnap = Get-Snapshot -VM $serverBase -Name "Base"

New-VM -Name "dc-02" `
    -VM $serverBase `
    -LinkedClone `
    -ReferenceSnapshot $serverSnap `
    -ResourcePool (Get-ResourcePool) `
    -Datastore (Get-Datastore)[0]

Get-NetworkAdapter -VM "dc-02" | Set-NetworkAdapter -NetworkName "480-WAN" -Confirm:$false
Start-VM -VM "dc-02"
```

---

### 19. Verified DHCP Address Assignment

**What you're doing:** Confirming linked clones receive DHCP addresses from dc1

**Check from vSphere Client:**
- Selected each linked clone VM
- Clicked Summary tab
- Looked for IP Address under VM Hardware section
- **Expected:** IP in range 10.0.17.101-150

**Check from PowerShell:**
```powershell
# Wait a moment for VMs to boot and get DHCP
Start-Sleep -Seconds 60

# Get IP addresses of all linked clones
Get-VM | Where-Object {$_.Name -match "ubuntu-01|vyos-01|dc-02"} | Select Name, PowerState, @{N="IPAddress";E={$_.Guest.IPAddress[0]}}
```

**Expected output:**
```
Name         PowerState  IPAddress
----         ----------  ---------
ubuntu-01    PoweredOn   10.0.17.1XX
vyos-01      PoweredOn   10.0.17.1XX
dc-02        PoweredOn   10.0.17.1XX
```

**Verify from xubuntu-wan:**
```bash
# Ping each linked clone
ping -c 4 10.0.17.1XX  # ubuntu-01 IP
ping -c 4 10.0.17.1XX  # vyos-01 IP
ping -c 4 10.0.17.1XX  # dc-02 IP
```

---

### 20. Tested SSH Access to Linux Clones

**Verified ubuntu-01 accessible:**
```bash
# From xubuntu-wan
ssh deployer@10.0.17.1XX  # ubuntu-01 IP

# Once connected:
hostname  # Should show: ubuntu-server-base (or similar)
ip addr   # Verify IP address
exit
```

**Tested vyos-01:**
```bash
# Default vyos credentials (if not changed in base)
ssh vyos@10.0.17.1XX  # vyos-01 IP

# Default password: vyos (change immediately!)
```

---

## Summary of Created VMs

### Base VMs (Templates - Do Not Power On)
| VM Name | Type | Purpose | Snapshot |
|---------|------|---------|----------|
| server2019-base | Windows Server 2019 | Windows base template | Base |
| xubuntu-base | Xubuntu Desktop | Linux desktop template | Base |
| vyos-base | VyOS Router | Firewall/router template | Base |
| ubuntu-server-base | Ubuntu Server 22.04 | Linux server template | Base |

### Linked Clones (Active VMs)
| VM Name | Parent | IP Address | Status |
|---------|--------|------------|--------|
| ubuntu-01 | ubuntu-server-base | 10.0.17.1XX (DHCP) | Running |
| vyos-01 | vyos-base | 10.0.17.1XX (DHCP) | Running |
| dc-02 | server2019-base | 10.0.17.1XX (DHCP) | Running |

---

## PowerCLI Commands Reference

### Connection Management
```powershell
# Connect to vCenter
Connect-VIServer -Server vcenter.yourname.local -User yourname-adm@yourname.local

# Disconnect
Disconnect-VIServer -Confirm:$false

# Check connection status
$global:DefaultVIServer
```

### VM Operations
```powershell
# List all VMs
Get-VM

# Get specific VM
Get-VM -Name "vm-name"

# Power on VM
Start-VM -VM "vm-name"

# Power off VM
Stop-VM -VM "vm-name" -Confirm:$false

# Get VM details
Get-VM -Name "vm-name" | Select Name, PowerState, NumCpu, MemoryGB, UsedSpaceGB
```

### Snapshot Operations
```powershell
# List snapshots
Get-Snapshot -VM "vm-name"

# Create snapshot
New-Snapshot -VM "vm-name" -Name "snapshot-name" -Description "description"

# Remove snapshot
Remove-Snapshot -Snapshot (Get-Snapshot -VM "vm-name" -Name "snapshot-name") -Confirm:$false
```

### Clone Operations
```powershell
# Full clone
New-VM -Name "clone-name" -VM "source-vm" -ResourcePool (Get-ResourcePool) -Datastore (Get-Datastore)[0]

# Linked clone from snapshot
New-VM -Name "clone-name" -VM "source-vm" -LinkedClone -ReferenceSnapshot (Get-Snapshot -VM "source-vm" -Name "Base") -ResourcePool (Get-ResourcePool) -Datastore (Get-Datastore)[0]
```

### Network Operations
```powershell
# List port groups
Get-VirtualPortGroup

# Get network adapter
Get-NetworkAdapter -VM "vm-name"

# Set network
Get-NetworkAdapter -VM "vm-name" | Set-NetworkAdapter -NetworkName "480-WAN" -Confirm:$false
```

---

## Troubleshooting Guide

### PowerShell/PowerCLI Issues

**Problem:** PowerShell command not found
```bash
Solution:
# Verify PowerShell installed
which pwsh

# If not found, reinstall:
sudo apt install -y powershell
```

**Problem:** PowerCLI module not loading
```powershell
Solution:
# Check module path
$env:PSModulePath

# Reimport module
Import-Module VMware.PowerCLI

# If fails, reinstall:
Install-Module -Name VMware.PowerCLI -Force -AllowClobber
```

**Problem:** Certificate errors when connecting
```powershell
Solution:
# Ignore invalid certificates (lab only!)
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore -Confirm:$false
```

---

### Base VM Extraction Issues

**Problem:** Cannot find snapshot
```powershell
Solution:
# List all snapshots for VM
Get-Snapshot -VM "vm-name"

# If "Base" snapshot doesn't exist, create it:
New-Snapshot -VM "vm-name" -Name "Base" -Description "Baseline snapshot"
```

**Problem:** Out of datastore space
```powershell
Solution:
# Check datastore capacity
Get-Datastore | Select Name, CapacityGB, FreeSpaceGB

# Use thin provisioning:
New-VM ... -DiskStorageFormat Thin

# Or delete unnecessary VMs/snapshots
```

**Problem:** VM won't clone
```powershell
Solution:
# Ensure source VM is powered off
Stop-VM -VM "source-vm" -Confirm:$false

# Verify snapshot exists and is accessible
Get-Snapshot -VM "source-vm" -Name "Base"

# Check for sufficient resources
Get-Datastore
Get-VMHost
```

---

### Linked Clone Issues

**Problem:** Linked clone won't power on
```powershell
Solution:
# Check parent VM and snapshot still exist
Get-VM -Name "parent-base"
Get-Snapshot -VM "parent-base" -Name "Base"

# Verify network adapter connected
Get-NetworkAdapter -VM "clone-name" | Set-NetworkAdapter -StartConnected $true -Confirm:$false

# Check VM logs
Get-VMHost | Get-Log
```

**Problem:** No DHCP address assigned
```bash
Solution:
1. Verify DHCP service running on dc1:
   ssh administrator@dc1
   Get-DhcpServerv4Scope

2. Check DHCP has available addresses:
   Get-DhcpServerv4Lease -ScopeId 10.0.17.0

3. Check VM network adapter:
   - Correct network (480-WAN)
   - Connected and started
   
4. Inside VM, check network configuration:
   # Ubuntu
   ip addr
   sudo dhclient -v
   
   # Windows
   ipconfig /all
   ipconfig /renew
```

**Problem:** Cannot SSH to linked clone
```bash
Solution:
# Check IP address from vCenter
# Verify VM is on 480-WAN network
# Test connectivity:
ping 10.0.17.1XX

# Check SSH service running inside VM (from console)
sudo systemctl status ssh
sudo systemctl start ssh

# Check firewall rules
sudo ufw status
sudo ufw allow ssh
```

---

## Deliverable 1: Extracted Base VMs (from 4.2)

### Required Video Content:

#### 1. Show All Extracted Base VMs
**In vSphere Client or PowerShell:**
```powershell
# List all base VMs
Get-VM | Where-Object {$_.Name -like "*-base"} | Select Name, PowerState, NumCpu, MemoryGB, UsedSpaceGB | Format-Table -AutoSize
```

**Must show:**
- server2019-base (from dc1)
- xubuntu-base (from xubuntu-wan)
- vyos-base (from 480-fw)
- ubuntu-server-base (newly created)

#### 2. Show Extraction Code
**Display your PowerShell script:**
```powershell
# Show saved extraction script
Get-Content ~/extraction-script.ps1

# Or show the commands used
```

**Narrate:**
- What each command does
- Source VM and snapshot
- New base VM created
- Why using snapshots

#### 3. Demonstrate Sample Run
**Run extraction command live:**
```powershell
# Example: Extract another base (if needed) or show existing process
$vm = Get-VM -Name "dc1"
$snap = Get-Snapshot -VM $vm -Name "Base"
Get-Snapshot -VM $vm

# Explain what you're seeing
```

---

## Deliverable 2: Running Linked Clones (from 4.3)

### Required Video Content:

#### 1. Show Running Linked Clones
**In vSphere Client:**
- Navigate to VMs and Templates
- Show each linked clone:
  - ubuntu-01
  - vyos-01
  - dc-02 (or server-01)

**Or in PowerShell:**
```powershell
# Show all linked clones
Get-VM | Where-Object {$_.Name -match "ubuntu-01|vyos-01|dc-02"} | Select Name, PowerState, @{N="IPAddress";E={$_.Guest.IPAddress[0]}} | Format-Table -AutoSize
```

#### 2. Verify DHCP Addresses
**Show IP addresses for each clone:**
```powershell
# Display IPs
Get-VM "ubuntu-01" | Select Name, @{N="IP";E={$_.Guest.IPAddress[0]}}
Get-VM "vyos-01" | Select Name, @{N="IP";E={$_.Guest.IPAddress[0]}}
Get-VM "dc-02" | Select Name, @{N="IP";E={$_.Guest.IPAddress[0]}}
```

**Verify IPs are in DHCP range:**
- Should be 10.0.17.101-150
- All different addresses
- All on 480-WAN network

#### 3. Test Connectivity
**From xubuntu-wan:**
```bash
# Ping each linked clone
ping -c 4 10.0.17.1XX  # ubuntu-01
ping -c 4 10.0.17.1XX  # vyos-01
ping -c 4 10.0.17.1XX  # dc-02

# SSH to ubuntu-01
ssh deployer@10.0.17.1XX
hostname
ip addr
exit
```

---

## Milestone Proof Requirements

### Video Demonstration Checklist:
- [ ] Voice narration throughout
- [ ] Professional presentation
- [ ] Clear screen capture

### Technical Components to Show:
- [ ] PowerShell/PowerCLI installed on xubuntu-wan
- [ ] Connected to vCenter via PowerCLI
- [ ] All base VMs visible and powered off
- [ ] Extraction script displayed and explained
- [ ] Sample extraction command run
- [ ] All linked clones visible and powered on
- [ ] DHCP addresses shown for each clone (10.0.17.101-150)
- [ ] Network connectivity tested
- [ ] SSH access demonstrated to Linux clone

### Documentation Walkthrough:
- [ ] Installation steps documented
- [ ] PowerCLI commands saved
- [ ] Extraction script saved
- [ ] Deployment script created
- [ ] Chronological diary entries
- [ ] Screenshots of key steps
- [ ] Troubleshooting notes (if any issues)
- [ ] Lessons learned

---

## Grading Criteria

### Technical Deliverables (1 point):
- ✅ PowerShell and PowerCLI installed on xubuntu-wan
- ✅ Successfully extracted base VMs from dc1, xubuntu, vyos
- ✅ Created new Ubuntu Server base VM
- ✅ Extraction code documented and demonstrated
- ✅ Linked clones deployed and running
- ✅ All clones received DHCP addresses (10.0.17.101-150)
- ✅ Network connectivity verified
- ✅ Professional video with voice narration

### Documentation (1 point):
- ✅ Comprehensive tech journal
- ✅ All commands documented
- ✅ Scripts saved and explained
- ✅ Screenshots of key steps
- ✅ Chronological reflections
- ✅ Troubleshooting documented
- ✅ Professional organization
- ✅ Video walkthrough of documentation

---

## Key Learning Outcomes

### PowerCLI Automation
- Installing PowerShell on Linux
- Managing vCenter via command line
- Automating VM operations
- Script creation for repeatable tasks

### VM Management
- Understanding snapshots
- Extracting base images from snapshots
- Difference between full and linked clones
- Storage optimization with linked clones

### Infrastructure as Code
- Scripting infrastructure deployment
- Parameterized scripts for flexibility
- Error handling in automation
- Documentation for repeatability

### Best Practices
- Never modify base VMs directly
- Always work from snapshots
- Use linked clones for testing
- Document all automation scripts
- Version control for scripts

---

## Next Steps

After completing this milestone, you have:
- Automated VM deployment capability
- Reusable base VM templates
- Rapid deployment via linked clones
- Foundation for advanced automation

**Future work may include:**
- Ansible playbooks for configuration management
- Terraform for infrastructure as code
- CI/CD pipelines for automated testing
- Network automation integration
- Advanced PowerCLI scripting