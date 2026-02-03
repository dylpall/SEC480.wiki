# Milestone 2.2 - vCenter Deployment

## Overview
This milestone builds on Milestones 1 and 2.1 by deploying VMware vCenter Server Appliance (VCSA) and integrating the ESXi host into centralized management. This provides a unified interface for managing virtualization infrastructure.

---

## Prerequisites Check

### Verify Milestone Completion
- ✅ Milestone 1: ESXi host installed and configured
- ✅ Milestone 2.1: Active Directory Domain Controller (dc1) operational
- ✅ DNS services functioning on dc1
- ✅ xubuntu-wan management workstation accessible

---

## Part 1: Preparatory Configuration

### 1. Downloaded vCenter Server Appliance (VCSA) ISO
- Located VCSA 8.0 ISO file
- Uploaded ISO to ESXi datastore
- Verified ISO file integrity and size
- **Note:** Using vSphere/vCenter 8.0 (video demos may reference older versions)

### 2. Configured DNS Records for vCenter and ESXi

**From xubuntu-wan, SSH to dc1:**
```bash
ssh administrator@10.0.17.4
```

**Created DNS A Records (if not already done):**
```powershell
# Add vcenter A record
Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "yourname.local" -IPv4Address 10.0.17.3

# Add ESXi host A record (super-jgmtX)
Add-DnsServerResourceRecordA -Name "super-jgmtX" -ZoneName "yourname.local" -IPv4Address 192.168.3.X

# Verify DNS records
Get-DnsServerResourceRecord -ZoneName "yourname.local" -RRType A
```

**Created DNS PTR Records:**
```powershell
# Add vcenter PTR record
Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "vcenter.yourname.local"

# Add ESXi PTR record
Add-DnsServerResourceRecordPtr -Name "X" -ZoneName "3.168.192.in-addr.arpa" -PtrDomainName "super-jgmtX.yourname.local"
```

### 3. Configured xubuntu-wan DNS Settings

**Modified network configuration to use domain controller as DNS:**
```bash
# Edit netplan configuration
sudo nano /etc/netplan/00-installer-config.yaml
```

**Updated configuration:**
```yaml
network:
  version: 2
  ethernets:
    ens160:
      addresses:
        - 10.0.17.100/24
      gateway4: 10.0.17.2
      nameservers:
        addresses:
          - 10.0.17.4  # DC1 DNS server
        search:
          - yourname.local
```

**Applied network configuration:**
```bash
sudo netplan apply
```

**Verified DNS resolution:**
```bash
# Test DNS resolution for vcenter
nslookup vcenter.yourname.local

# Should return: 10.0.17.3

# Test DNS resolution for ESXi host
nslookup super-jgmtX.yourname.local
```

### 4. Added ESXi Host to /etc/hosts (Temporary Workaround)

**If DNS not immediately working, added temporary host entry:**
```bash
sudo nano /etc/hosts
```

**Added entries:**
```
10.0.17.3    vcenter.yourname.local vcenter
192.168.3.X  super-jgmtX.yourname.local super-jgmtX
```

**Verified connectivity:**
```bash
ping vcenter.yourname.local
ping super-jgmtX.yourname.local
```

### 5. Synchronized Time Settings on ESXi Host

**Logged into ESXi web interface:**
- Navigated to: `https://192.168.3.X` (ESXi host IP)

**Configured NTP:**
- Selected **Host** from left navigation
- Clicked **Manage** tab
- Selected **Time & Date** section
- Clicked **Edit NTP Settings**

**NTP Configuration:**
- **NTP Service Startup Policy:** Start and stop with host
- **NTP Servers:** `pool.ntp.org`
- Saved configuration

**Started NTP Service:**
- Navigated to **Host → Manage → Services**
- Located **NTP Daemon** service
- Clicked **Start** (if not running)
- Verified **Policy:** "Start and stop with host"

**Verified time synchronization:**
```bash
# From xubuntu-wan, check ESXi time
ssh root@192.168.3.X date

# Compare with local time
date
```

---

## Part 2: vCenter Server Appliance Installation

### 6. Mounted VCSA ISO on xubuntu-wan

**From xubuntu-wan:**
```bash
# Create mount point
sudo mkdir -p /mnt/vcsa

# Mount VCSA ISO (assuming ISO copied to xubuntu-wan or accessible via datastore)
sudo mount -o loop /path/to/VMware-VCSA-all-8.0.x-xxxxx.iso /mnt/vcsa

# Verify mount
ls /mnt/vcsa
```

**Alternative method - Mount from ESXi datastore:**
- Attached VCSA ISO to xubuntu-wan virtual CD/DVD drive in ESXi
- ISO automatically mounted to `/media/user/VMware VCSA/`

### 7. Navigated to VCSA Installer
```bash
# Navigate to Linux 64-bit installer directory
cd /media/user/VMware\ VCSA/vcsa-ui-installer/lin64

# List files to verify
ls -la

# Launch installer
./installer
```

### 8. Stage 1: Deploy vCenter Server Appliance

**Installer GUI launched - Stage 1 Configuration:**

#### Welcome Screen
- Read introduction
- Clicked **Next**

#### End User License Agreement
- Accepted EULA
- Clicked **Next**

#### Deployment Type
- Selected: **Install** (new vCenter deployment)
- Clicked **Next**

#### vCenter Server Deployment Target
- **ESXi host or vCenter Server name:** `192.168.3.X` or `super-jgmtX.yourname.local`
- **HTTPS port:** `443`
- **User name:** `root`
- **Password:** [ESXi root password]
- Accepted certificate warning
- Clicked **Next**

#### Set up vCenter Server VM
- **VM name:** `vcenter` or `vcenter.yourname.local`
- **Set root password:** [Created strong password - DOCUMENTED AND SAVED]
  - **CRITICAL:** Cannot be reset by instructor
  - Used same password for both root and SSO admin for simplicity
- Clicked **Next**

#### Select Deployment Size
- Selected: **Tiny** (up to 10 hosts, 100 VMs)
  - Suitable for lab environment
- Clicked **Next**

#### Select Datastore
- **Datastore:** Selected secondary datastore (if available) or primary datastore
- **Enable Thin Disk Mode:** ✅ **CHECKED** (IMPORTANT - saves space)
- Clicked **Next**

#### Configure Network Settings
- **Network:** `480-WAN`
- **IP version:** `IPv4`
- **IP assignment:** `Static`
- **FQDN:** `vcenter.yourname.local`
- **IP address:** `10.0.17.3`
- **Subnet mask:** `255.255.255.0` (or `/24`)
- **Default gateway:** `10.0.17.2`
- **DNS servers:** `10.0.17.4`
- **HTTP proxy:** [Left blank]
- Clicked **Next**

#### Ready to Complete Stage 1
- Reviewed all settings
- Clicked **Finish**
- **Stage 1 deployment started** (10-20 minutes)
  - Progress bar appeared
  - ☕ Coffee break time

### 9. Stage 2: Set Up vCenter Server

**After Stage 1 completed, Stage 2 automatically launched:**

#### Stage 2 Introduction
- Clicked **Next**

#### vCenter Server Configuration
- **Time synchronization mode:** `Synchronize time with the ESXi host`
- **SSH access:** `Enabled` (useful for troubleshooting)
- Clicked **Next**

#### SSO Configuration (Single Sign-On)
- **Create new SSO domain:** Selected
- **Domain name:** `vsphere.local` (default)
- **SSO password:** [Same as root password - DOCUMENTED AND SAVED]
  - **Username will be:** `administrator@vsphere.local`
- Clicked **Next**

#### Configure CEIP (Customer Experience Improvement Program)
- **Join CEIP:** Unchecked (optional)
- Clicked **Next**

#### Ready to Complete Stage 2
- Reviewed settings summary
- Clicked **Finish**
- **Stage 2 setup started** (10-20 minutes)
  - Progress bar appeared
  - ☕ Second coffee break

### 10. Post-Installation Verification

**After Stage 2 completed:**
- Installer displayed completion message
- **vCenter Server FQDN:** `vcenter.yourname.local`
- **vCenter Server IP:** `10.0.17.3`
- **vSphere Client URL:** `https://vcenter.yourname.local/ui`
- **Getting Started URL:** `https://vcenter.yourname.local:5480`

**Verified VCSA VM in ESXi:**
- Logged into ESXi web interface
- Confirmed VCSA VM appeared in inventory
- Verified VM was powered on
- Checked VM resource usage (CPU, RAM, disk)

---

## Part 3: Initial vCenter Access and Configuration

### 11. Logged into vSphere Client

**From xubuntu-wan web browser:**
```
https://vcenter.yourname.local/ui
```

**Login credentials:**
- **User name:** `administrator@vsphere.local`
- **Password:** [SSO password set during installation]

**Verified successful login:**
- vSphere Client interface loaded
- No initial errors in UI

### 12. Created Datacenter

**In vSphere Client:**
- Right-clicked on vCenter server name in inventory
- Selected **New Datacenter**
- **Datacenter name:** `480-yourname` (e.g., `480-dylan`)
- Clicked **OK**
- Verified datacenter appeared in inventory tree

### 13. Added ESXi Host to Datacenter

**Right-clicked on newly created datacenter:**
- Selected **Add Host**

**Add Host Wizard:**

#### Name and Location
- **Host name or IP address:** `super-jgmtX.yourname.local` or `192.168.3.X`
- **Port:** `443`
- Clicked **Next**

#### Connection Settings
- **User name:** `root`
- **Password:** [ESXi root password]
- Accepted certificate warning (if prompted)
- Clicked **Next**

#### Host Summary
- Reviewed host hardware information
- Verified correct ESXi host
- Clicked **Next**

#### Assign License
- Selected **Evaluation Mode** (60-day trial)
- **Note:** Individual licenses no longer provided per video
- Clicked **Next**

#### Lockdown Mode
- **Lockdown mode:** Disabled (for now)
- Clicked **Next**

#### VM Location
- Left default (VMs stay in current location)
- Clicked **Next**

#### Ready to Complete
- Reviewed summary
- Clicked **Finish**

### 14. Verified Host Addition

**Confirmed in vSphere Client:**
- ESXi host appeared under `480-yourname` datacenter
- Host showed **Connected** status
- All existing VMs visible (dc1, xubuntu-wan, 480-fw, etc.)
- Resource usage displayed correctly

**Checked host details:**
- Clicked on ESXi host in inventory
- Reviewed **Summary** tab:
  - Hardware information
  - CPU and memory usage
  - Storage capacity
  - Network adapters
  - Running VMs

---

## Configuration Summary

### vCenter Server Details
| Parameter | Value |
|-----------|-------|
| **FQDN** | vcenter.yourname.local |
| **IP Address** | 10.0.17.3 |
| **Gateway** | 10.0.17.2 |
| **DNS Server** | 10.0.17.4 |
| **Network** | 480-WAN |
| **Deployment Size** | Tiny |
| **Disk Mode** | Thin Provisioned |

### SSO Configuration
| Parameter | Value |
|-----------|-------|
| **SSO Domain** | vsphere.local |
| **Administrator** | administrator@vsphere.local |
| **Password** | [Documented - cannot be reset] |

### Datacenter Configuration
| Parameter | Value |
|-----------|-------|
| **Datacenter Name** | 480-yourname |
| **ESXi Host** | super-jgmtX.yourname.local |
| **Host Status** | Connected |
| **License Mode** | Evaluation (60 days) |

---

## Important Notes

### Critical Passwords to Save
1. **vCenter Root Password:** Used for VCSA appliance management (port 5480)
2. **SSO Administrator Password:** Used for vSphere Client login (administrator@vsphere.local)
3. **Note:** Instructor cannot reset these passwords - keep them documented

### Installation Timeline
- **Stage 1 (Deploy VCSA):** 10-20 minutes
- **Stage 2 (Configure VCSA):** 10-20 minutes
- **Total installation time:** 20-40 minutes
- **Recommendation:** Use coffee breaks during progress bars

### Future Work (Not Completed in This Milestone)
- SSO integration with Active Directory
- vCenter updates and patches
- Additional datacenter configuration
- These will be covered in subsequent mini-labs

### DNS Requirements
- **Critical:** `nslookup vcenter.yourname.local` must resolve to 10.0.17.3
- **Critical:** DNS reverse lookup must work for installation to succeed
- If DNS fails, installation will error during Stage 1

---

## Troubleshooting Notes

### Common Installation Issues

**Stage 1 Fails with DNS Error:**
```bash
# Verify DNS resolution from xubuntu-wan
nslookup vcenter.yourname.local
nslookup 10.0.17.3

# If fails, check DNS server on dc1
# From dc1:
Get-DnsServerResourceRecord -ZoneName "yourname.local" -Name "vcenter"

# If missing, add it:
Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "yourname.local" -IPv4Address 10.0.17.3
```

**Cannot Connect to ESXi Host During Installation:**
```bash
# Verify ESXi host reachable
ping 192.168.3.X

# Verify ESXi web interface accessible
curl -k https://192.168.3.X

# Check firewall rules on 480-fw
# Ensure port 443 allowed from 10.0.17.0/24 to 192.168.3.X
```

**Time Synchronization Issues:**
```bash
# Check ESXi NTP status via SSH
ssh root@192.168.3.X
esxcli system ntp get

# Restart NTP service if needed
/etc/init.d/ntpd restart

# Verify time is synced
date
```

**Thin Provisioning Not Selected:**
- If forgot to enable thin disk mode, VCSA will consume ~300GB
- Must restart installation to fix
- Always verify "Enable Thin Disk Mode" is checked

**Installer Won't Launch:**
```bash
# Verify ISO mounted correctly
mount | grep vcsa

# Check permissions on installer
ls -la /media/user/VMware\ VCSA/vcsa-ui-installer/lin64/installer

# If permission denied, make executable
chmod +x /media/user/VMware\ VCSA/vcsa-ui-installer/lin64/installer
```

**Stage 2 Hangs or Fails:**
- Usually related to network connectivity
- Verify VCSA VM has network connectivity in ESXi
- Check 480-WAN virtual switch configuration
- Ensure firewall allows traffic between VCSA and ESXi management network

### Verification Commands

**From xubuntu-wan:**
```bash
# Verify vCenter web interface accessible
curl -k https://vcenter.yourname.local

# Check vCenter appliance management interface
curl -k https://vcenter.yourname.local:5480

# Test DNS resolution
dig vcenter.yourname.local
dig -x 10.0.17.3

# Verify network connectivity
traceroute vcenter.yourname.local
```

**From vSphere Client:**
- Check datacenter appears in inventory
- Verify ESXi host shows "Connected" status
- Confirm all VMs visible under host
- Review any alarms or warnings in Summary tab

---

## Deliverable Video Requirements

### Video Must Demonstrate:
1. **VCSA VM Running in ESXi:**
   - Show ESXi web interface
   - Display VCSA VM in inventory
   - Verify VM is powered on
   - Show VM resource allocation

2. **vSphere Client Access:**
   - Login to vCenter at `https://vcenter.yourname.local/ui`
   - Show datacenter `480-yourname` created
   - Display ESXi host added to datacenter
   - Show host status as "Connected"
   - Verify all VMs visible

3. **DNS Resolution:**
   - Demonstrate `nslookup vcenter.yourname.local` resolves correctly
   - Show forward and reverse DNS working

4. **Tech Journal Walkthrough (Quick review):**
   - Highlight key configuration steps documented
   - Show chronological diary entries
   - Display any commands or scripts used

### Video Submission Options:
- Upload directly to course submission portal
- Host on Google Drive and provide link
- Host on GitHub and provide link

---

## Grading Criteria

### Requirements for Completion:
- ✅ VCSA 8.0 successfully installed and running
- ✅ Datacenter `480-yourname` created in vCenter
- ✅ ESXi host added to datacenter with "Connected" status
- ✅ DNS records properly configured for vCenter
- ✅ Time synchronization configured between ESXi and NTP
- ✅ Video demonstration showing all components working
- ✅ Comprehensive tech journal documentation
- ✅ Professional and organized documentation with chronological diary

### Documentation Must Include:
- Detailed installation steps with screenshots
- All configuration settings used
- DNS configuration commands
- Troubleshooting steps taken (if any)
- Passwords documented in secure location (not in public journal)
- Chronological diary of daily work completed