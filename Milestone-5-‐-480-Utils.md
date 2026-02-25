# Milestone 5 - 480-utils PowerShell Module

### Installed Visual Studio Code on xubuntu-wan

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

### Installed PowerShell Extension in VS Code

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

### Configured Git for Source Control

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

### Connected GitHub Account to VS Code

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

### Module Structure

```
480-utils/
├── 480-utils.psm1           # Main module file
├── 480drivers.psm1          # Script file to run
├── 480config.json           # Configuration file
```

---

### Created Configuration File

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

## Testing and Documentation

### Tested Module Functions

**From PowerShell in repository directory:**
```powershell
# Launch PowerShell
pwsh

# Run test script
./test-480-utils.ps1

# Test linked clone creation
New-480LinkedClone

# With parameters
New-480LinkedClone -VMName "ubuntu-server-base" -CloneName "ubuntu-test-01" -SnapshotName "Base"
```

---

### Committed Code to GitHub

**What you're doing:** Using version control to track your work

**From terminal in repository directory:**

#### Checked Git Status
```bash
# See what files changed
git status
```

#### Added Files to Staging
```bash
# Add specific files
git add 480-utils.psm1
git add 480-config.json.template
git add test-480-utils.ps1
git add .gitignore

# Or add all modified files
git add .
```

#### Committed Changes
```bash
# Commit with descriptive message
git commit -m "Initial implementation of 480-utils module"
```

#### Pushed to GitHub
```bash
git push
```

**Verified on GitHub:**
- Navigated to repository on GitHub website
- Confirmed files uploaded
- Checked commit history

---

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
```

### Connection Management
```powershell
# Connect to vCenter
Connect-VIServer -Server "vcenter.local" -User "admin" -Password "pass"

# Disconnect
Disconnect-VIServer -Confirm:$false

# Check current connection
$global:DefaultVIServer
```