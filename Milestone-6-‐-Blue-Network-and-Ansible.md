# Milestone 6 - Blue Network and vyos Provisioning with Ansible


### Updated Module Exports

```powershell
# Export module functions
Export-ModuleMember -Function @(
    'Get-480Config',
    'Connect-480vCenter',
    'New-480LinkedClone',
    'New-480FullClone',
    'Start-MyVM',
    'Stop-MyVM',
    'New-480Network',        # NEW
    'Get-480IP'              # NEW
)
```

---

### 6. Tested Network Functions

**From PowerShell:**
```powershell
# Launch PowerShell
pwsh

# Navigate to module directory
cd ~/modules/480-utils

# Import updated module
Import-Module ./480-utils.psm1 -Force

# Test 1: Create Blue network
New-480Network -SwitchName "Blue1" -PortGroupName "Blue1"
```

**Expected output:**
```
=== Creating New Virtual Network ===
Target ESXi Host: super-jgmt1.yourname.local
Creating virtual switch: Blue1
✓ Virtual switch created successfully
Creating port group: Blue1 on switch Blue1
✓ Port group created successfully

=== Network Configuration ===
ESXi Host:      super-jgmt1.yourname.local
Virtual Switch: Blue1
Port Group:     Blue1
VLAN ID:        0
=== Network Creation Complete ===
```

**Verified in vSphere Client:**
- Navigated to ESXi host → Configure → Virtual Switches
- Confirmed Blue1 switch exists
- Confirmed Blue1 port group exists

**Test 2: Get IP address of existing VM:**
```powershell
# Test with powered-on VM
Get-480IP -VMName "xubuntu-wan"

# Test showing all IPs
Get-480IP -VMName "dc1" -ShowAllIPs
```

**Expected output:**
```
=== VM Network Information ===
VM Name:        xubuntu-wan
Power State:    PoweredOn
Network Adapter: Network adapter 1
MAC Address:    00:50:56:XX:XX:XX
IP Address:     10.0.17.100
```

---

## Part 2: Blue Firewall Deployment (Milestone 6.2)

### 7. Cloned vyos Firewall for Blue Network

**What you're doing:** Deploying a new vyos firewall for the Blue network

**Reference:** Demo video covering Deliverables 2, 3, and 4

**From PowerShell:**
```powershell
# Ensure module loaded
Import-Module ./480-utils.psm1 -Force

# Clone vyos-base to create blueX-fw (replace X with your super number)
New-480LinkedClone -VMName "vyos-base" -CloneName "blue1-fw" -SnapshotName "Base"
```

**When prompted:**
- Select appropriate datastore
- **Do NOT power on yet** - leave powered off
- Firewall will be configured via Ansible before first boot

**Verified creation:**
```powershell
# Check VM exists
Get-VM -Name "blue1-fw"

# Should show PowerState: PoweredOff
```

**Expected output:**
```
Name         PowerState Num CPUs MemoryGB
----         ---------- -------- --------
blue1-fw     PoweredOff 2        2.000
```

---

### 8. Created VM Power Management Functions

**What you're doing:** Adding functions to start and stop VMs

**In `480-utils.psm1`, add new region:**
```powershell
#region VM Management Functions

<#
.SYNOPSIS
    Starts one or more virtual machines
.DESCRIPTION
    Powers on specified VM(s). Accepts single VM name or array of names.
    Note: Function name different from PowerCLI Start-VM to avoid conflicts.
.PARAMETER VMName
    Name of VM or array of VM names to start
.PARAMETER Wait
    Wait for VM to fully boot before returning
.EXAMPLE
    Start-480VM -VMName "ubuntu-01"
.EXAMPLE
    Start-480VM -VMName "ubuntu-01","blue1-fw" -Wait
#>
function Start-480VM {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory=$true, ValueFromPipeline=$true)]
        [string[]]$VMName,
        
        [Parameter(Mandatory=$false)]
        [switch]$Wait
    )
    
    begin {
        Write-Host "`n=== Starting Virtual Machine(s) ===" -ForegroundColor Cyan
        
        # Ensure connected to vCenter
        if (-not $global:DefaultVIServer) {
            Write-Host "Not connected to vCenter. Connecting..." -ForegroundColor Yellow
            Connect-480vCenter | Out-Null
        }
        
        if (-not $global:DefaultVIServer) {
            Write-Error "Failed to connect to vCenter. Cannot proceed."
            return
        }
    }
    
    process {
        foreach ($name in $VMName) {
            try {
                Write-Host "`nProcessing VM: $name" -ForegroundColor Cyan
                
                # Get VM
                $vm = Get-VM -Name $name -ErrorAction Stop
                
                # Check current power state
                if ($vm.PowerState -eq 'PoweredOn') {
                    Write-Host "VM '$name' is already powered on" -ForegroundColor Yellow
                    continue
                }
                
                # Start VM
                Write-Host "Starting VM: $name" -ForegroundColor Yellow
                Start-VM -VM $vm -Confirm:$false -ErrorAction Stop | Out-Null
                
                Write-Host "✓ VM '$name' started successfully" -ForegroundColor Green
                
                # Wait for VMware Tools if requested
                if ($Wait) {
                    Write-Host "Waiting for VMware Tools to start..." -ForegroundColor Yellow
                    $timeout = 120  # 2 minutes
                    $elapsed = 0
                    
                    while ($elapsed -lt $timeout) {
                        $vm = Get-VM -Name $name
                        if ($vm.Guest.State -eq 'Running') {
                            Write-Host "✓ VMware Tools is running" -ForegroundColor Green
                            break
                        }
                        Start-Sleep -Seconds 5
                        $elapsed += 5
                    }
                    
                    if ($elapsed -ge $timeout) {
                        Write-Warning "Timeout waiting for VMware Tools on '$name'"
                    }
                }
            }
            catch {
                Write-Error "Failed to start VM '$name': $_"
                Write-Host "Error Details: $($_.Exception.Message)" -ForegroundColor Red
            }
        }
    }
    
    end {
        Write-Host "`n=== VM Start Operation Complete ===`n" -ForegroundColor Cyan
    }
}

<#
.SYNOPSIS
    Stops one or more virtual machines
.DESCRIPTION
    Powers off specified VM(s). Can perform graceful shutdown or hard power off.
    Note: Function name different from PowerCLI Stop-VM to avoid conflicts.
.PARAMETER VMName
    Name of VM or array of VM names to stop
.PARAMETER Graceful
    Perform graceful shutdown (requires VMware Tools)
.PARAMETER Force
    Skip confirmation prompt
.EXAMPLE
    Stop-480VM -VMName "ubuntu-01"
.EXAMPLE
    Stop-480VM -VMName "ubuntu-01" -Graceful -Force
#>
function Stop-480VM {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory=$true, ValueFromPipeline=$true)]
        [string[]]$VMName,
        
        [Parameter(Mandatory=$false)]
        [switch]$Graceful,
        
        [Parameter(Mandatory=$false)]
        [switch]$Force
    )
    
    begin {
        Write-Host "`n=== Stopping Virtual Machine(s) ===" -ForegroundColor Cyan
        
        # Ensure connected to vCenter
        if (-not $global:DefaultVIServer) {
            Write-Host "Not connected to vCenter. Connecting..." -ForegroundColor Yellow
            Connect-480vCenter | Out-Null
        }
        
        if (-not $global:DefaultVIServer) {
            Write-Error "Failed to connect to vCenter. Cannot proceed."
            return
        }
    }
    
    process {
        foreach ($name in $VMName) {
            try {
                Write-Host "`nProcessing VM: $name" -ForegroundColor Cyan
                
                # Get VM
                $vm = Get-VM -Name $name -ErrorAction Stop
                
                # Check current power state
                if ($vm.PowerState -eq 'PoweredOff') {
                    Write-Host "VM '$name' is already powered off" -ForegroundColor Yellow
                    continue
                }
                
                # Confirm unless Force specified
                if (-not $Force) {
                    $confirm = Read-Host "Stop VM '$name'? (y/n)"
                    if ($confirm -ne 'y' -and $confirm -ne 'Y') {
                        Write-Host "Skipping VM '$name'" -ForegroundColor Yellow
                        continue
                    }
                }
                
                # Stop VM
                if ($Graceful) {
                    Write-Host "Performing graceful shutdown of VM: $name" -ForegroundColor Yellow
                    Shutdown-VMGuest -VM $vm -Confirm:$false -ErrorAction Stop | Out-Null
                    Write-Host "Graceful shutdown initiated (may take time)" -ForegroundColor Yellow
                } else {
                    Write-Host "Stopping VM: $name" -ForegroundColor Yellow
                    Stop-VM -VM $vm -Confirm:$false -ErrorAction Stop | Out-Null
                    Write-Host "✓ VM '$name' stopped successfully" -ForegroundColor Green
                }
            }
            catch {
                Write-Error "Failed to stop VM '$name': $_"
                Write-Host "Error Details: $($_.Exception.Message)" -ForegroundColor Red
            }
        }
    }
    
    end {
        Write-Host "`n=== VM Stop Operation Complete ===`n" -ForegroundColor Cyan
    }
}

#endregion
```

---

### 9. Created Network Adapter Configuration Function

**What you're doing:** Adding function to set VM network adapters

**Add to VM Management Functions region:**
```powershell
<#
.SYNOPSIS
    Sets network adapter(s) on a virtual machine
.DESCRIPTION
    Configures one or more network adapters on a VM to connect to specified network(s).
    Can set specific adapter by index or all adapters.
.PARAMETER VMName
    Name of the virtual machine
.PARAMETER NetworkName
    Name of the network/port group to connect to
.PARAMETER AdapterNumber
    Specific adapter number to configure (1-based index). If not specified, sets first adapter.
.PARAMETER AllAdapters
    Switch to set all adapters to the same network
.EXAMPLE
    Set-480Network -VMName "blue1-fw" -NetworkName "Blue1" -AdapterNumber 2
    (Sets second network adapter to Blue1 network)
.EXAMPLE
    Set-480Network -VMName "ubuntu-01" -NetworkName "480-WAN"
    (Sets first adapter to 480-WAN)
#>
function Set-480Network {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory=$true)]
        [string]$VMName,
        
        [Parameter(Mandatory=$true)]
        [string]$NetworkName,
        
        [Parameter(Mandatory=$false)]
        [int]$AdapterNumber,
        
        [Parameter(Mandatory=$false)]
        [switch]$AllAdapters
    )
    
    begin {
        Write-Host "`n=== Setting VM Network Adapter ===" -ForegroundColor Cyan
        
        # Ensure connected to vCenter
        if (-not $global:DefaultVIServer) {
            Write-Host "Not connected to vCenter. Connecting..." -ForegroundColor Yellow
            Connect-480vCenter | Out-Null
        }
        
        if (-not $global:DefaultVIServer) {
            Write-Error "Failed to connect to vCenter. Cannot proceed."
            return
        }
    }
    
    process {
        try {
            # Get VM
            Write-Host "Looking for VM: $VMName" -ForegroundColor Cyan
            $vm = Get-VM -Name $VMName -ErrorAction Stop
            
            if (-not $vm) {
                throw "VM '$VMName' not found"
            }
            
            Write-Host "Found VM: $($vm.Name)" -ForegroundColor Green
            
            # Verify network exists
            Write-Host "Verifying network: $NetworkName" -ForegroundColor Cyan
            $network = Get-VirtualPortGroup -Name $NetworkName -ErrorAction Stop
            
            if (-not $network) {
                throw "Network '$NetworkName' not found"
            }
            
            Write-Host "Found network: $($network.Name)" -ForegroundColor Green
            
            # Get network adapters
            $adapters = Get-NetworkAdapter -VM $vm
            
            if (-not $adapters) {
                throw "No network adapters found on VM '$VMName'"
            }
            
            Write-Host "`nVM has $($adapters.Count) network adapter(s)" -ForegroundColor Cyan
            
            # Display current adapter configuration
            Write-Host "`nCurrent Adapter Configuration:" -ForegroundColor Cyan
            $adapters | ForEach-Object {
                $index = $adapters.IndexOf($_) + 1
                Write-Host "  Adapter $index : $($_.NetworkName) (MAC: $($_.MacAddress))" -ForegroundColor White
            }
            
            # Determine which adapters to configure
            if ($AllAdapters) {
                $adaptersToSet = $adapters
                Write-Host "`nSetting ALL adapters to network: $NetworkName" -ForegroundColor Yellow
            } elseif ($AdapterNumber) {
                if ($AdapterNumber -lt 1 -or $AdapterNumber -gt $adapters.Count) {
                    throw "Invalid adapter number. VM has $($adapters.Count) adapter(s)."
                }
                $adaptersToSet = @($adapters[$AdapterNumber - 1])
                Write-Host "`nSetting adapter $AdapterNumber to network: $NetworkName" -ForegroundColor Yellow
            } else {
                # Default: set first adapter
                $adaptersToSet = @($adapters[0])
                Write-Host "`nSetting first adapter to network: $NetworkName" -ForegroundColor Yellow
            }
            
            # Set network on selected adapters
            foreach ($adapter in $adaptersToSet) {
                $index = $adapters.IndexOf($adapter) + 1
                
                Write-Host "Configuring adapter $index..." -ForegroundColor Yellow
                
                Set-NetworkAdapter -NetworkAdapter $adapter `
                    -NetworkName $NetworkName `
                    -StartConnected $true `
                    -Confirm:$false `
                    -ErrorAction Stop | Out-Null
                
                Write-Host "✓ Adapter $index set to $NetworkName" -ForegroundColor Green
            }
            
            # Display updated configuration
            Write-Host "`nUpdated Adapter Configuration:" -ForegroundColor Cyan
            $updatedAdapters = Get-NetworkAdapter -VM $vm
            $updatedAdapters | ForEach-Object {
                $index = $updatedAdapters.IndexOf($_) + 1
                Write-Host "  Adapter $index : $($_.NetworkName) (MAC: $($_.MacAddress))" -ForegroundColor White
            }
            
            Write-Host "`n✓ Network configuration updated successfully" -ForegroundColor Green
        }
        catch {
            Write-Error "Failed to set network: $_"
            Write-Host "Error Details: $($_.Exception.Message)" -ForegroundColor Red
            return $null
        }
    }
    
    end {
        Write-Host "=== Network Configuration Complete ===`n" -ForegroundColor Cyan
    }
}
```

---

### 10. Updated Module Exports (Again)

**Update export list at bottom of `480-utils.psm1`:**
```powershell
# Export module functions
Export-ModuleMember -Function @(
    'Get-480Config',
    'Connect-480vCenter',
    'New-480LinkedClone',
    'New-480FullClone',
    'Test-480VMNameAvailable',
    'Get-480AvailableDatastores',
    'Test-480CloneParameters',
    'New-480Network',
    'Get-480IP',
    'Start-480VM',           # NEW
    'Stop-480VM',            # NEW
    'Set-480Network'         # NEW
)
```

---

### 11. Tested VM Management Functions

**What you're doing:** Verifying power management and network functions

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

### 12. Committed Module Updates to GitHub

**What you're doing:** Saving your work to version control
```bash
# Check status
git status

# Add modified files
git add 480-utils.psm1

# Commit with descriptive message
git commit -m "Milestone 6: Add networking and VM management functions

- Added New-480Network for virtual switch/port group creation
- Added Get-480IP to retrieve VM network information
- Added Start-480VM and Stop-480VM for power management
- Added Set-480Network for network adapter configuration
- Created Blue1 network infrastructure
- Deployed blue1-fw firewall (powered off for Ansible config)"

# Push to GitHub
git push origin main
```

---

## Part 3: Ansible Installation and Configuration (Milestone 6.3)

### 13. Installed Ansible on xubuntu-wan

**What you're doing:** Installing Ansible automation tool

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

#### Installed Ansible via pip
```bash
# Install Ansible using pip (recommended for latest version)
pip3 install --user ansible

# Add Ansible to PATH (add to ~/.bashrc for persistence)
echo 'export PATH=$PATH:~/.local/bin' >> ~/.bashrc
source ~/.bashrc

# Verify installation
ansible --version
```

**Expected output:**
```
ansible [core 2.XX.X]
  config file = None
  configured module search path = ['/home/user/.ansible/plugins/modules']
  ansible python module location = /home/user/.local/lib/python3.X/site-packages/ansible
  ansible collection location = /home/user/.ansible/collections
  executable location = /home/user/.local/bin/ansible
  python version = 3.X.X
```

**Alternative - Install via apt (may be older version):**
```bash
sudo apt install -y ansible
```

---

### 14. Created Ansible Directory Structure

**What you're doing:** Organizing Ansible files
```bash
# Create Ansible workspace
mkdir -p ~/ansible-480
cd ~/ansible-480

# Create directory structure
mkdir -p inventories
mkdir -p playbooks
mkdir -p roles
mkdir -p group_vars
mkdir -p host_vars

# Create .gitignore for sensitive files
cat > .gitignore << 'EOF'
# Ansible sensitive files
*.vault
*vault.yml
group_vars/all/vault.yml
host_vars/*/vault.yml

# SSH keys
*.pem
*.key
id_rsa*

# Sensitive configs
480-config.json
*-config.json
EOF
```

**Directory structure:**
```
ansible-480/
├── inventories/          # Host inventory files
├── playbooks/            # Ansible playbooks
├── roles/                # Ansible roles
├── group_vars/           # Group variables
├── host_vars/            # Host-specific variables
└── .gitignore            # Git ignore rules
```

---

### 15. Created Ansible Inventory File

**What you're doing:** Defining hosts Ansible will manage

**Created inventory file:** `inventories/480-hosts.yml`
```yaml
---
# Ansible inventory for SYS480 infrastructure

all:
  children:
    # Management systems
    management:
      hosts:
        xubuntu-wan:
          ansible_host: 10.0.17.100
          ansible_user: deployer
    
    # Windows domain controllers
    domain_controllers:
      hosts:
        dc1:
          ansible_host: 10.0.17.4
          ansible_user: administrator
          ansible_connection: winrm
          ansible_port: 5985
          ansible_winrm_transport: ntlm
    
    # VyOS firewalls
    vyos_firewalls:
      hosts:
        480-fw:
          ansible_host: 10.0.17.2
          ansible_user: vyos
          ansible_network_os: vyos
        # blue1-fw will be added after configuration
        # blue1-fw:
        #   ansible_host: TBD
        #   ansible_user: vyos
        #   ansible_network_os: vyos
    
    # Linux servers
    linux_servers:
      hosts:
        # Add Linux VMs here as deployed

# Group variables
management:
  vars:
    ansible_python_interpreter: /usr/bin/python3

linux_servers:
  vars:
    ansible_python_interpreter: /usr/bin/python3

vyos_firewalls:
  vars:
    ansible_connection: network_cli
    ansible_network_os: vyos
    ansible_python_interpreter: /usr/bin/python3
```

---

### 16. Created Ansible Configuration File

**What you're doing:** Configuring Ansible behavior

**Created:** `ansible.cfg`
```ini
[defaults]
# Inventory file location
inventory = ./inventories/480-hosts.yml

# Disable host key checking (lab environment only!)
host_key_checking = False

# Set default remote user
remote_user = deployer

# Timeout settings
timeout = 30

# Display settings
stdout_callback = yaml
bin_ansible_callbacks = True

# Retry files
retry_files_enabled = False

# Gathering facts
gathering = smart
fact_caching = jsonfile
fact_caching_connection = /tmp/ansible_facts
fact_caching_timeout = 86400

# SSH settings
[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
pipelining = True

# Privilege escalation
[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False
```

---

### 17. Generated SSH Key for Ansible (if needed)

**What you're doing:** Creating SSH key for passwordless authentication
```bash
# Check if SSH key exists
ls -la ~/.ssh/id_rsa

# If not exists, generate new key
ssh-keygen -t rsa -b 4096 -C "ansible-480" -f ~/.ssh/id_rsa -N ""

# Display public key
cat ~/.ssh/id_rsa.pub
```

**Copy public key to target hosts (for passwordless SSH):**
```bash
# Copy to xubuntu-wan itself (for testing)
ssh-copy-id deployer@10.0.17.100

# Will be used later for other Linux hosts
# ssh-copy-id deployer@<other-linux-host>
```

---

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
