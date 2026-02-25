# Milestone 5 - 480-utils PowerShell Module

### 1. Installed Visual Studio Code on xubuntu-wan

#### Downloaded and Installed VS Code
````bash
# Update package lists
sudo apt update

# Install VS Code
sudo apt install code

# Verify installation
code --version
````

#### Launched VS Code
```bash
code
```
Or you can search for it in Applications

### 2. Installed PowerShell Extension in VS Code

**In VS Code:**

#### Opened Extensions Panel
- Clicked **Extensions** icon in left sidebar (or `Ctrl+Shift+X`)
- Searched for: "PowerShell"

#### Installed PowerShell Extension
- Found: **PowerShell** by Microsoft
- Clicked **Install**
- Waited for installation to complete
- Extension automatically activated

---

### 3. Configured Git for Source Control

**From xubuntu-wan terminal:**

#### Installed Git
````bash
# Check if git installed
git --version

# If not installed:
sudo apt install git
````

#### Configured Git User Identity
````bash
# Set your name
git config --global user.name

# Set your email
git config --global user.email

# Verify configuration
git config --global --list
````

---

### 4. Connected GitHub Account to VS Code

**In VS Code:**

#### Installed GitHub Extension (if needed)
- Opened Extensions (`Ctrl+Shift+X`)
- Searched for: "GitHub Pull Requests and Issues"
- Installed extension by GitHub

#### Signed into GitHub
- Clicked **Accounts** icon in bottom-left corner
- Selected **Sign in to sync settings**
- Choose **Sign in with GitHub**
- Browser opened for GitHub authentication
- Authorized VS Code to access GitHub
- Returned to VS Code (should show GitHub username)

---

### 5. Module Structure

```
480-utils/
├── 480-utils.psm1           # Main module file
├── 480-utils.psd1           # Module manifest (optional)
├── 480-config.json          # Configuration file
├── README.md                # Documentation
├── .gitignore               # Git ignore rules
└── examples/                # Usage examples (optional)
    └── example-usage.ps1
```

---

### 6. Created Configuration File

**In VS Code, created new file:** `480-config.json`
```json
{
    "vcenter_server": "vcenter.yourname.local",
    "datacenter": "480-yourname",
    "default_datastore": "datastore1",
    "default_network": "480-WAN",
    "default_snapshot": "Base"
}
```

---

## Part 5: Testing and Documentation

### 13. Tested Module Functions

**From PowerShell in repository directory:**
```powershell
# Launch PowerShell
pwsh

# Run test script
./test-480-utils.ps1
```

# Test linked clone creation
New-480LinkedClone

# With parameters
New-480LinkedClone -VMName "ubuntu-server-base" -CloneName "ubuntu-test-01" -SnapshotName "Base"
````

**Manual testing - Full Clone:**
````powershell
# Test full clone creation
New-480FullClone

# With parameters
New-480FullClone -VMName "server2019-base" -CloneName "dc-test-01"
````

**Error handling tests:**
````powershell
# Test with invalid VM name
New-480LinkedClone -VMName "nonexistent-vm" -CloneName "test"
# Expected: Error message about VM not found

# Test with existing clone name
New-480LinkedClone -VMName "ubuntu-server-base" -CloneName "ubuntu-01"
# Expected: Error about VM name already exists (if ubuntu-01 exists)

# Test with invalid snapshot
New-480LinkedClone -VMName "ubuntu-server-base" -CloneName "test" -SnapshotName "InvalidSnapshot"
# Expected: Error about snapshot not found
````

---

### 14. Committed Code to GitHub

**What you're doing:** Using version control to track your work

**From terminal in repository directory:**

#### Checked Git Status
````bash
# See what files changed
git status
````

#### Added Files to Staging
````bash
# Add specific files
git add 480-utils.psm1
git add 480-config.json.template
git add test-480-utils.ps1
git add .gitignore

# Or add all modified files
git add .
````

#### Committed Changes
````bash
# Commit with descriptive message
git commit -m "Initial implementation of 480-utils module

- Created module skeleton with configuration functions
- Implemented New-480LinkedClone function
- Implemented New-480FullClone function  
- Added helper functions for validation
- Created test script for module functions
- Added error handling and user prompts"
````

#### Pushed to GitHub
````bash
# Push to main branch
git push origin main

# If first push and branch tracking not set
git push -u origin main
````

**Verified on GitHub:**
- Navigated to repository on GitHub website
- Confirmed files uploaded
- Checked commit history

---

### 15. Created README Documentation

**What you're doing:** Writing documentation for your module

**Created/updated `README.md`:**
````markdown
# 480-utils PowerShell Module

PowerShell module for VMware automation in SYS480 course.

## Features

- VM cloning (linked and full clones)
- vCenter connection management
- Configuration file support
- Error handling and validation
- Interactive parameter prompts

## Installation

1. Clone this repository:
```bash
   git clone https://github.com/yourusername/480-utils.git
   cd 480-utils
```

2. Create configuration file:
```bash
   cp 480-config.json.template 480-config.json
   # Edit 480-config.json with your settings
```

3. Import module:
```powershell
   Import-Module ./480-utils.psm1
```

## Usage

### Connect to vCenter
```powershell
Connect-480vCenter
```

### Create Linked Clone
```powershell
# Interactive prompts
New-480LinkedClone

# With parameters
New-480LinkedClone -VMName "ubuntu-server-base" -CloneName "ubuntu-01"
```

### Create Full Clone
```powershell
# Interactive prompts
New-480FullClone

# With parameters
New-480FullClone -VMName "server2019-base" -CloneName "dc-02"
```

## Functions

### Connection Functions
- `Get-480Config` - Load configuration from JSON file
- `Connect-480vCenter` - Connect to vCenter server

### Cloning Functions
- `New-480LinkedClone` - Create linked clone from snapshot
- `New-480FullClone` - Create full (independent) clone

### Helper Functions
- `Test-480VMNameAvailable` - Check if VM name is available
- `Get-480AvailableDatastores` - List datastores with free space
- `Test-480CloneParameters` - Validate clone parameters

## Configuration

Edit `480-config.json`:
```json
{
    "vcenter_server": "vcenter.yourname.local",
    "vcenter_user": "yourname-adm@yourname.local",
    "vcenter_password": "YourPassword",
    "datacenter": "480-yourname",
    "default_datastore": "datastore1",
    "default_network": "480-WAN",
    "default_snapshot": "Base"
}
```

## Testing

Run test script:
```powershell
./test-480-utils.ps1
```

---

### Helper Functions

#### Test-480VMNameAvailable
```powershell
# Check if name available
$available = Test-480VMNameAvailable -VMName "new-vm"
if ($available) {
    Write-Host "Name is available"
}
```

#### Get-480AvailableDatastores
```powershell
# List datastores with at least 20GB free
Get-480AvailableDatastores -MinFreeSpaceGB 20 | Format-Table
```

#### Test-480CloneParameters
```powershell
# Validate parameters before cloning
$valid = Test-480CloneParameters `
    -VMName "ubuntu-server-base" `
    -CloneName "new-vm" `
    -SnapshotName "Base"

if ($valid) {
    # Proceed with clone
}
```

---

## Useful PowerCLI Functions

### VM Management
```powershell
# List all VMs
Get-VM

# Get specific VM
Get-VM -Name "vm-name"

# Get VM details
Get-VM -Name "vm-name" | Select-Object Name, PowerState, NumCpu, MemoryGB, UsedSpaceGB

# Power operations
Start-VM -VM "vm-name"
Stop-VM -VM "vm-name" -Confirm:$false
Restart-VM -VM "vm-name" -Confirm:$false
```

### Snapshot Management
```powershell
# List snapshots
Get-Snapshot -VM "vm-name"

# Get specific snapshot
Get-Snapshot -VM "vm-name" -Name "Base"

# Create snapshot
New-Snapshot -VM "vm-name" -Name "snapshot-name" -Description "description"

# Remove snapshot
Remove-Snapshot -Snapshot (Get-Snapshot -VM "vm-name" -Name "snapshot-name")
```

### Resource Management
```powershell
# Get datastores
Get-Datastore

# Get datastore details
Get-Datastore | Select-Object Name, FreeSpaceGB, CapacityGB | Format-Table

# Get resource pools
Get-ResourcePool

# Get folders
Get-Folder
````

### Connection Management
```powershell
# Connect to vCenter
Connect-VIServer -Server "vcenter.local" -User "admin" -Password "pass"

# Disconnect
Disconnect-VIServer -Confirm:$false

# Check current connection
$global:DefaultVIServer
```

---

## Troubleshooting Guide

### Module Import Issues

**Problem:** Module not found
```powershell
Solution:
# Verify file exists
Test-Path ./480-utils.psm1

# Import with full path
Import-Module /full/path/to/480-utils.psm1 -Force

# Check module loaded
Get-Module
```

**Problem:** Functions not available after import
```powershell
Solution:
# Check Export-ModuleMember in .psm1
# Ensure all functions listed

# Reimport with force
Import-Module ./480-utils.psm1 -Force

# List exported functions
Get-Command -Module 480-utils
```

---

### Configuration Issues

**Problem:** Configuration file not found
```bash
Solution:
# Verify file exists
ls -la 480-config.json

# Check file location (should be in same directory as .psm1)
pwd

# Create from template
cp 480-config.json.template 480-config.json
nano 480-config.json
```

**Problem:** Invalid JSON in configuration
```powershell
Solution:
# Test JSON validity
Get-Content 480-config.json | ConvertFrom-Json

# Common JSON errors:
# - Missing commas
# - Trailing commas
# - Unescaped quotes
# - Missing closing braces
```

---

### Clone Creation Issues

**Problem:** "VM not found" error
```powershell
Solution:
# List all VMs
Get-VM

# Check exact name (case-sensitive)
Get-VM | Where-Object {$_.Name -like "*base*"}

# Use exact name from output
New-480LinkedClone -VMName "exact-vm-name"
```

**Problem:** "Snapshot not found" error
```powershell
Solution:
# List all snapshots for VM
Get-Snapshot -VM "vm-name"

# Create snapshot if missing
New-Snapshot -VM "vm-name" -Name "Base"

# Use correct snapshot name
New-480LinkedClone -VMName "vm-name" -SnapshotName "correct-snapshot-name"
```

**Problem:** "VM name already exists" error
```powershell
Solution:
# Choose different name
New-480LinkedClone -VMName "source" -CloneName "unique-name"

# Or remove existing VM first (careful!)
Get-VM -Name "existing-name" | Remove-VM -DeletePermanently -Confirm:$false
```

**Problem:** Insufficient datastore space
```powershell
Solution:
# Check available space
Get-Datastore | Select-Object Name, FreeSpaceGB, CapacityGB

# Use datastore with more space
New-480LinkedClone -Datastore "datastore-with-space"

# Delete old VMs/snapshots to free space
```

---

**Problem:** Certificate errors
````powershell
Solution:
# Ignore invalid certificates (lab only!)
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore -Confirm:$false

# Verify setting
Get-PowerCLIConfiguration
````

---

### Git/GitHub Issues

**Problem:** Cannot push to GitHub
```bash
Solution:
# Check remote URL
git remote -v

# Configure authentication
git config --global credential.helper store

# Use personal access token instead of password
# GitHub → Settings → Developer settings → Personal access tokens
```

**Problem:** Merge conflicts
```bash
Solution:
# Pull latest changes first
git pull origin main

# Resolve conflicts in files
# Edit files, remove conflict markers

# Stage resolved files
git add .

# Commit merge
git commit -m "Resolved merge conflicts"

# Push
git push
```