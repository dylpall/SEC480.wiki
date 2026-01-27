# ESXi Host Setup - Step-by-Step Process Notes

## Pre-Installation Setup

### 1. Created Bootable ESXi USB Installer
- Downloaded ESXi 8.x ISO from VMware
- Used RUFUS (from Microsoft Store) to create bootable USB
- Prepared USB stick with ESXi installer

### 2. Accessed Physical Server
- Connected to assigned physical server in Freeman data center
- Used iKVM (IP-based KVM) to access server console remotely
- Verified server hardware was accessible and operational

## ESXi Installation

### 3. Booted from USB Installer
- Inserted bootable USB into physical server
- Accessed BIOS/boot menu during server startup
- Selected USB device as boot source
- ESXi installer loaded successfully

### 4. Ran ESXi Installation Wizard
- Accepted VMware license agreement
- Selected target storage device
- Set root password for ESXi host
- Confirmed installation settings
- Installation completed and removed USB stick
- Rebooted server into ESXi

## Network Configuration

### 5. Configured Management Network (Static IP)
- Accessed ESXi Direct Console User Interface (DCUI)
- Navigated to "Configure Management Network"
- Set static IP configuration:
  - IP Address: (from course IP spreadsheet - assigned host IP)
  - Subnet Mask: 255.255.255.0
  - Default Gateway: 192.168.3.250
  - DNS Servers: champlain.dns / cyber.local.dns
- Applied network settings and restarted management network
- **Note:** DHCP may or may not assign initially, but static required
<img width="764" height="172" alt="image" src="https://github.com/user-attachments/assets/90fb85c0-d077-4ea1-bbb1-01f95abcd17d" />

<img width="230" height="226" alt="image" src="https://github.com/user-attachments/assets/33e21a8c-a9c8-4156-8d63-de45ecf5808e" />

### 6. Verified Network Connectivity
- Tested management interface accessibility
- Ensured ESXi host could communicate on Freeman 192.168.3.0/24 network
- Verified DNS resolution

## ESXi Web Interface Access

### 7. Logged into ESXi Web Client
- Opened browser and navigated to ESXi host IP (https://[host-ip])
- Logged in with root credentials
- Verified ESXi web interface loaded properly
<img width="2535" height="706" alt="Screenshot 2026-01-27 171318" src="https://github.com/user-attachments/assets/b34865d2-bd4e-4f73-8805-0f4aa9b597f4" />

### 8. IPMI Interface Management (Optional)
- Evaluated IPMI connection necessity
- **Option:** Removed IPMI interface connection (not mandatory)
- Course rack has sufficient switch ports to leave IPMI connected if desired

## Storage Configuration

### 9. Configured Secondary Datastores
- Checked for additional available storage devices
- **If existing datastore present:**
  - Deleted old/existing datastore completely
  - Removed any existing VMs, files, or partitions
  - Recreated fresh datastore from scratch
- Formatted and mounted new datastore(s)
- Verified all datastores visible and accessible
<img width="548" height="199" alt="image" src="https://github.com/user-attachments/assets/f26f1dd8-ca8f-417e-9b75-3c262ea14e0c" />

## Virtual Networking Setup

### 10. Created Virtual 480-WAN Network
- Navigated to Networking → Virtual Switches
- Created new virtual switch for 480-WAN
- Configured port group for WAN connectivity
- Referenced "ISOs & Networking" demo (using X: drive instead of class webserver)
- Verified virtual network configuration
<img width="695" height="487" alt="image" src="https://github.com/user-attachments/assets/dc65dcd0-ae71-4274-9283-2d40dca85afa" />

## Virtual Machine Deployments

### 11. Deployed 480-fw (Gateway/Firewall)
- Uploaded ISO to datastore (if needed)
- Created new virtual machine for 480-fw
- Configured VM settings:
  - Assigned appropriate network interfaces (WAN + LAN)
  - Allocated CPU/RAM/storage resources
- Installed firewall OS (likely pfSense/OPNsense)
- Configured as cyber.local gateway system
- Referenced "480-fw" demo for configuration details
<img width="638" height="153" alt="image" src="https://github.com/user-attachments/assets/8f8ba342-9bc7-4cb6-9e92-36163697de83" />

### 12. Deployed xubuntu-wan VM
- Created new virtual machine for xubuntu-wan
- Connected to 480-WAN virtual network
- Installed Xubuntu using base-vms script
- Configured VM settings:
  - **Hostname:** xubuntu-wan
  - **IP Address:** 10.0.17.100
  - **Administrative user:** (created named user account)
- Applied any necessary system configurations
<img width="651" height="184" alt="image" src="https://github.com/user-attachments/assets/aa61adc5-ca0d-40e0-b9cf-75e777d050fc" />
<img width="585" height="502" alt="image" src="https://github.com/user-attachments/assets/ae6fb195-c73a-4dd9-ac0f-0a758359652d" />

## Testing & Verification

### 13. Connectivity Testing from xubuntu-wan
- Logged into xubuntu-wan VM
- Ran `tracepath champlain.edu` - verified 4 hops
- Printed IP address configuration: `ip addr show`
- Tested web connectivity: `curl champlain.edu` or browsed to site
- Verified gateway routing through 480-fw working properly

### 14. Final Verification
- Confirmed all VMs powered on and operational
- Tested inter-VM connectivity
- Verified firewall rules functioning correctly
- Ensured management access to ESXi host stable

## Documentation

### Created Tech Journal Entries
- Documented all configuration steps with commands/screenshots
- Linked configuration files and references
- Prepared structured walkthrough for video demonstration

### Recorded Proof Video
- Demonstrated tracepath from xubuntu-wan to champlain.edu (4 hops)
- Showed IP configuration (10.0.17.100)
- Displayed named administrative user
- Tested web connectivity to champlain.edu
- Walked through all tech journal/wiki content generated

---

## Key Points to Remember

- **Static IP required** for ESXi management network (from course spreadsheet)
- **Delete and recreate** any existing secondary datastores
- **Network diagram** shows topology: Freeman network → ESXi → 480-fw → internal VMs
- **Individual environment** on 10.0.17.0/24 subnet (yourname.local)
- **IPMI optional** - enough switch ports to leave connected if desired

## Network Topology Overview
```
Internet
    ↓
Freeman 192.168.3.0/24 (CYBER.LOCAL)
    ↓
ESXi Host (192.168.3.x)
    ↓
480-fw (Firewall)
    ↓
480-WAN Network
    ↓
Individual Environment (10.0.17.0/24)
    ├── xubuntu-wan (10.0.17.100)
    ├── vcenter (10.0.17.3)
    └── mgmt-wan (10.0.17.100)
```

## Troubleshooting Notes

### Common Issues
- **No network connectivity after ESXi install:** Verify correct NIC selected for management network
- **Cannot access web interface:** Check firewall rules, verify static IP configuration
- **VM network issues:** Ensure virtual switch and port groups properly configured
- **Datastore errors:** Completely remove and recreate existing datastores

### Helpful Commands

**From xubuntu-wan:**
```bash
# Check IP configuration
ip addr show

# Test connectivity
ping 192.168.3.250  # Room gateway
tracepath champlain.edu

# Test web access
curl champlain.edu
curl -I champlain.edu  # Headers only
```