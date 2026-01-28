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