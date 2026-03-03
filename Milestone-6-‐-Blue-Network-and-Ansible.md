# Milestone 6 - Blue Network and vyos Provisioning with Ansible



### Updated Module Exports

```powershell
# Export module functions
Export-ModuleMember -Function @(
    'Get-480Config',
    'Connect-480vCenter',
    'New-480LinkedClone',
    'New-480FullClone',
    'New-480Network',        # NEW
    'Get-480IP'              # NEW
)
```

---

### Tested Network Functions

**From PowerShell:**
```powershell
# Launch PowerShell
pwsh

# Navigate to module directory
cd ~/modules/480-utils

# Import updated module
Import-Module ./480-utils.psm1 -Force

# Test 1: Create Blue network
New-Network -SwitchName "BLUE23-LAN" -PortGroupName "BLUE23-LAN"
```

**Verified in vSphere Client:**
- Navigated to ESXi host → Configure → Virtual Switches
- Confirmed Blue1 switch exists
- Confirmed Blue1 port group exists

**Test 2: Get IP address of existing VM:**
```powershell
# Test with powered-on VM
Get-480IP -VMName "xubuntu-wan"
```

---

### Cloned vyos Firewall for Blue Network

**From PowerShell:**
```powershell
# Ensure module loaded
Import-Module ./480-utils.psm1 -Force

# Clone vyos-base to create blueX-fw (replace X with your super number)
FullClone -selected_vm $selectedVM -selected_datastore $selectedDatastore
```

**Verified creation:**
```powershell
# Check VM exists
Get-VM -Name "blue23-fw"

# Should show PowerState: PoweredOff
```

**Expected output:**
```
Name         PowerState Num CPUs MemoryGB
----         ---------- -------- --------
blue23-fw     PoweredOff 2        2.000
```

---

### Updated Module Exports

**Update export list at bottom of `480-utils.psm1`:**
```powershell
# Export module functions
Export-ModuleMember -Function @(
    'Get-480Config',
    'Connect-480vCenter',
    'New-480LinkedClone',
    'New-480FullClone',
    'New-480Network',
    'Get-480IP',
    'Start-480VM',           # NEW
    'Stop-480VM',            # NEW
    'Set-480Network'         # NEW
)
```

---

### 11. Tested VM Management Functions


**From PowerShell:**
```powershell
# Reload module
Import-Module ./480-utils.psm1 -Force

# Test 1: Start a VM
Start-480VM -VMName "blue1-fw"

# Test 2: Get IP of started VM (wait a moment for boot)
Start-Sleep -Seconds 30
Get-480IP -VMName "blue1-fw"

# Test 3: Set blue1-fw eth1 (second adapter) to Blue1 network
Set-480Network -VMName "blue1-fw" -NetworkName "Blue1" -AdapterNumber 2

# Test 4: Verify adapter configuration
Get-NetworkAdapter -VM "blue1-fw" | Select-Object Parent, Name, NetworkName, MacAddress | Format-Table

# Test 5: Stop the VM
Stop-480VM -VMName "blue1-fw" -Force
```

**Expected adapter configuration for blue1-fw:**
```
Adapter 1 (eth0): 480-WAN    (management/WAN interface)
Adapter 2 (eth1): Blue1      (internal Blue network interface)
```


---


### Installed Ansible on xubuntu-wan

**Reference:** 
- Ansible dependencies guide: https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies
- Sample demo video from course

**From xubuntu-wan terminal:**

#### Updated System and Installed Prerequisites
```bash
# Update package lists
sudo apt update

# Install dependencies
sudo apt install -y python3 python3-pip python3-dev git libffi-dev libssl-dev

# Verify Python installation
python3 --version
pip3 --version
```

**Ansible Dependencies**
```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version


cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```


### 18. Created Test Playbook for Ansible Ping

**What you're doing:** Creating a simple playbook to test connectivity

**Reference:** Sample demo video

**Created:** `playbooks/test-connection.yml`
```yaml
---
- name: Test Ansible connectivity with ping
  hosts: all
  gather_facts: no
  tasks:
    - name: Ping test
      ansible.builtin.ping:
      
    - name: Display success message
      ansible.builtin.debug:
        msg: "Successfully connected to {{ inventory_hostname }}"
```

---

### 19. Performed First Ansible Ping Test

**What you're doing:** Testing Ansible connectivity to hosts

**From ansible-480 directory:**

#### Test Single Host (xubuntu-wan)
```bash
# Test connection to xubuntu-wan
ansible xubuntu-wan -m ping

# With verbose output
ansible xubuntu-wan -m ping -vvv
```

**Expected successful output:**
```
xubuntu-wan | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

#### Test Management Group
```bash
# Test all hosts in management group
ansible management -m ping
```

#### Test All Hosts
```bash
# Test all hosts in inventory
ansible all -m ping
```

**Expected output for multiple hosts:**
```
xubuntu-wan | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
dc1 | UNREACHABLE! => {
    "changed": false,
    "msg": "..."
}
```

**Note:** Some hosts may be unreachable if they're not configured for Ansible yet (WinRM for Windows, network_cli for vyos). Focus on Linux hosts for now.

---

### 20. Ran Test Playbook

**What you're doing:** Executing your first Ansible playbook
```bash
# Run test playbook against specific hosts
ansible-playbook playbooks/test-connection.yml --limit management

# Run against all reachable hosts
ansible-playbook playbooks/test-connection.yml
```

**Expected output:**
```
PLAY [Test Ansible connectivity with ping] ************************************

TASK [Ping test] ***************************************************************
ok: [xubuntu-wan]

TASK [Display success message] *************************************************
ok: [xubuntu-wan] => {
    "msg": "Successfully connected to xubuntu-wan"
}

PLAY RECAP *********************************************************************
xubuntu-wan                : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

---

### 21. Initialized Git Repository for Ansible

**What you're doing:** Adding Ansible files to version control
```bash
# Navigate to ansible directory
cd ~/ansible-480

# Initialize git repository
git init

# Add remote (create repository on GitHub first)
git remote add origin https://github.com/yourusername/ansible-480.git

# Add files
git add .

# Commit
git commit -m "Initial Ansible setup for SYS480

- Created directory structure
- Added inventory file with hosts
- Configured ansible.cfg
- Created test connection playbook
- Successfully tested ansible ping
- Added .gitignore for sensitive files"

# Push to GitHub
git push -u origin main
```

---

## Deliverables Summary

### Deliverable 1: Network Functions Demo ✅

**Required video content:**

**Demonstrate New-480Network:**
```powershell
# Import module
Import-Module ~/workspace/480-utils/480-utils.psm1 -Force

# Create Blue network
New-480Network -SwitchName "Blue1" -PortGroupName "Blue1"
```

**Show in vSphere Client:**
- Navigate to ESXi host → Configure → Virtual Switches
- Show Blue1 switch and port group exist

**Demonstrate Get-480IP:**
```powershell
# Get IP of running VM
Get-480IP -VMName "xubuntu-wan"

# Show all IPs
Get-480IP -VMName "dc1" -ShowAllIPs
```

**Show output:**
- VM name, power state
- MAC address
- IP address

---

### Deliverable 2: blue1-fw Clone ✅

**Show cloning process:**
```powershell
Import-Module ~/workspace/480-utils/480-utils.psm1 -Force

# Clone vyos firewall
New-480LinkedClone -VMName "vyos-base" -CloneName "blue1-fw"

# Verify creation
Get-VM -Name "blue1-fw" | Select-Object Name, PowerState, NumCpu, MemoryGB
```

**Show in vSphere Client:**
- blue1-fw exists in inventory
- Power state: PoweredOff
- Network adapters visible (2 adapters)

---

### Deliverable 3: VM Power Management Functions ✅

**Demonstrate Start-480VM:**
```powershell
# Start single VM
Start-480VM -VMName "blue1-fw"

# Verify power state
Get-VM -Name "blue1-fw" | Select-Object Name, PowerState

# Start multiple VMs
Start-480VM -VMName "ubuntu-01","vyos-test"
```

**Demonstrate Stop-480VM:**
```powershell
# Stop with prompt
Stop-480VM -VMName "blue1-fw"

# Stop with force (no prompt)
Stop-480VM -VMName "blue1-fw" -Force

# Graceful shutdown
Stop-480VM -VMName "ubuntu-01" -Graceful -Force
```

---

### Deliverable 4: Set-480Network Function ✅

**Demonstrate on blue1-fw eth1 (adapter 2):**
```powershell
# Ensure blue1-fw is powered on
Start-480VM -VMName "blue1-fw"

# Show current adapter configuration
Get-NetworkAdapter -VM "blue1-fw" | Format-Table -Property Parent, Name, NetworkName, MacAddress

# Set eth1 (adapter 2) to Blue1 network
Set-480Network -VMName "blue1-fw" -NetworkName "Blue1" -AdapterNumber 2

# Verify configuration
Get-NetworkAdapter -VM "blue1-fw" | Format-Table -Property Parent, Name, NetworkName, MacAddress
```

**Expected final configuration:**
```
Name              NetworkName    MacAddress
----              -----------    ----------
Network adapter 1 480-WAN        00:50:56:XX:XX:XX
Network adapter 2 Blue1          00:50:56:XX:XX:XX
```

**Show in vSphere Client:**
- Right-click blue1-fw → Edit Settings
- Show Network Adapter 1 → 480-WAN
- Show Network Adapter 2 → Blue1

---

### Deliverable 5: Ansible Ping ✅

**Demonstrate Ansible installation:**
```bash
# Show Ansible version
ansible --version

# Show inventory file
cat ~/ansible-480/inventories/480-hosts.yml

# Show ansible.cfg
cat ~/ansible-480/ansible.cfg
```

**Demonstrate Ansible ping:**
```bash
# Ping single host
ansible xubuntu-wan -m ping

# Expected output:
# xubuntu-wan | SUCCESS => {
#     "changed": false,
#     "ping": "pong"
# }

# Ping management group
ansible management -m ping

# Run test playbook
ansible-playbook playbooks/test-connection.yml --limit management
```

**Show successful output:**
- SUCCESS message
- "ping": "pong" response
- Playbook execution summary

---

### Deliverable 6: GitHub Documentation and Code Review ✅

**Required video content:**

#### Part 1: 480-utils Module (5 minutes)
**Navigate to GitHub repository:**
- Show repository: `https://github.com/yourusername/480-utils`
- Open `480-utils.psm1`
- Walk through new functions:
  - **New-480Network** - Explain virtual switch/port group creation
  - **Get-480IP** - Explain MAC/IP retrieval
  - **Start-480VM / Stop-480VM** - Explain power management
  - **Set-480Network** - Explain network adapter configuration
- Point out error handling
- Show parameter validation
- Explain design decisions

**Narration points:**
- Why these functions needed
- How they integrate with existing functions
- Error handling approach
- Parameter flexibility (required vs optional)

#### Part 2: Ansible Configuration
**Navigate to ansible-480 repository:**
- Show repository: `https://github.com/yourusername/ansible-480`
- Open `inventories/480-hosts.yml`
  - Explain inventory structure
  - Show host groups
  - Explain connection variables
- Open `ansible.cfg`
  - Explain key settings
  - Why certain options chosen
- Open `playbooks/test-connection.yml`
  - Explain playbook structure
  - Tasks explained

**Narration points:**
- Directory structure organization
- Inventory design decisions
- Why certain Ansible settings chosen
- Security considerations (.gitignore)

#### Part 3: Tech Journal Review (5 minutes)
**Walk through journal entries:**
- Show milestone documentation page
- Highlight key sections:
  - Network creation process
  - Function development notes
  - Testing results
  - Ansible setup steps
  - Challenges and solutions
  - Lessons learned

**Key topics to cover:**
- Virtual networking concepts learned
- PowerCLI function development process
- Ansible installation and configuration
- Integration challenges
- Future enhancements planned

---


## Testing and Verification Guide

### Test Network Functions
```powershell
# Test network creation
New-480Network -SwitchName "TestNet" -PortGroupName "TestNet"

# Verify in vSphere Client
Get-VirtualSwitch -Name "TestNet"
Get-VirtualPortGroup -Name "TestNet"

# Test IP retrieval
Get-480IP -VMName "xubuntu-wan"

# Clean up test network
Get-VirtualPortGroup -Name "TestNet" | Remove-VirtualPortGroup -Confirm:$false
Get-VirtualSwitch -Name "TestNet" | Remove-VirtualSwitch -Confirm:$false
```

### Test VM Management
```powershell
# Create test VM if needed
New-480LinkedClone -VMName "ubuntu-server-base" -CloneName "test-vm"

# Test power operations
Start-480VM -VMName "test-vm"
Get-VM -Name "test-vm" | Select PowerState

Stop-480VM -VMName "test-vm" -Force
Get-VM -Name "test-vm" | Select PowerState

# Test network configuration
Set-480Network -VMName "test-vm" -NetworkName "480-WAN"
Get-NetworkAdapter -VM "test-vm" | Select NetworkName

# Clean up
Remove-VM -VM "test-vm" -DeletePermanently -Confirm:$false
```

### Test Ansible
```bash
# Test inventory
ansible-inventory --list

# Test host connectivity
ansible all -m ping

# Test specific group
ansible management -m ping

# Test playbook syntax
ansible-playbook playbooks/test-connection.yml --syntax-check

# Run playbook in check mode
ansible-playbook playbooks/test-connection.yml --check

# Run playbook
ansible-playbook playbooks/test-connection.yml
```



## Troubleshooting Guide

### PowerCLI Issues

**Problem:** New-480Network fails with "switch already exists"
```powershell
Solution:
# Check existing switches
Get-VirtualSwitch

# Remove old switch if needed
Get-VirtualSwitch -Name "Blue1" | Remove-VirtualSwitch -Confirm:$false

# Recreate
New-480Network -SwitchName "Blue1"
```

**Problem:** Get-480IP returns null
```powershell
Solution:
# Verify VM is powered on
Get-VM -Name "vm-name" | Select PowerState

# Check VMware Tools status
Get-VM -Name "vm-name" | Select @{N="Tools";E={$_.Guest.ToolsVersion}}

# Wait for IP assignment
Start-Sleep -Seconds 30
Get-480IP -VMName "vm-name"
```

**Problem:** Set-480Network fails
```powershell
Solution:
# Verify network exists
Get-VirtualPortGroup -Name "Blue1"

# Check adapter count
Get-NetworkAdapter -VM "vm-name"

# Use correct adapter number (1-based)
Set-480Network -VMName "vm-name" -NetworkName "Blue1" -AdapterNumber 2
```

---




# Deliverables

### Deliverable 2
<img width="547" height="307" alt="image" src="https://github.com/user-attachments/assets/7a4fc47c-9957-4ea5-8f53-7f7b639c0e2f" />

### Deliverable 3

### Started

<img width="451" height="260" alt="image" src="https://github.com/user-attachments/assets/e4f075a7-6470-49a6-b247-00450a757d94" />

<img width="829" height="480" alt="image" src="https://github.com/user-attachments/assets/90fa34b7-b99d-467f-8b5f-dfc66efe4659" />

### Stopped

<img width="451" height="245" alt="image" src="https://github.com/user-attachments/assets/b4d75556-195c-4a47-b1aa-f55628e8445b" />

<img width="834" height="461" alt="image" src="https://github.com/user-attachments/assets/67480ffd-1a47-4845-a4a8-11978f2f7176" />


### Deliverable 4

<img width="700" height="303" alt="image" src="https://github.com/user-attachments/assets/f4d2d746-5156-49b8-b0a0-57184a50ba47" />


### Deliverable 5
<img width="938" height="130" alt="image" src="https://github.com/user-attachments/assets/92a59da8-bfd1-4d13-9a8f-3222a3bb9ef3" />
