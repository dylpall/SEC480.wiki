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

# Create Blue network
New-Network -SwitchName "BLUE23-LAN" -PortGroupName "BLUE23-LAN"
```

**Verified in vSphere Client:**
- Navigated to ESXi host → Configure → Virtual Switches
- Confirmed Blue1 switch exists
- Confirmed Blue1 port group exists

**Get IP address of existing VM:**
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

### Tested VM Management Functions

**From PowerShell:**
```powershell
# Reload module
Import-Module ./480-utils.psm1 -Force

# 1: Start VM
Start-480VM -VMName "blue1-fw"

# 2: Get IP of started VM (wait a moment for boot)
Start-Sleep -Seconds 30
Get-480IP -VMName "blue1-fw"

# 3: Set blue1-fw eth1 (second adapter) to Blue1 network
Set-480Network -VMName "blue1-fw" -NetworkName "Blue1" -AdapterNumber 2

# 4: Verify adapter configuration
Get-NetworkAdapter -VM "blue1-fw" | Select-Object Parent, Name, NetworkName, MacAddress | Format-Table

# 5: Stop VM
Stop-480VM -VMName "blue1-fw" -Force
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

---

## Testing and Verification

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
