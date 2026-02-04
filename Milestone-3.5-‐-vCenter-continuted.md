# Milestone 3.5 - vCenter Updates & SSO Integration

## Overview
This milestone continues from Milestone 2.2 (vCenter deployment) by updating vSphere to the latest version and integrating Single Sign-On (SSO) with Active Directory for centralized authentication.

---

## Prerequisites Check

### Verify Previous Milestones Complete
- ✅ Milestone 1: ESXi host installed and operational
- ✅ Milestone 2.1: Active Directory Domain Controller (dc1) functional
- ✅ Milestone 2.2: vCenter Server deployed and accessible
- ✅ DNS records properly configured
- ✅ Time synchronization configured

---

## Part 1: vCenter Update

### 1. Accessed vCenter Appliance Management Interface

**What you're doing:** Logging into the appliance management console (not the vSphere Client)

**From xubuntu-wan web browser:**
```
https://vcenter.yourname.local:5480
```

**Login credentials:**
- **User name:** `root`
- **Password:** [vCenter root password set during installation]

**Verified successful login:**
- VAMI (vCenter Appliance Management Interface) loaded
- Dashboard showing system health

---

### 2. Navigated to Update Section

**In VAMI interface:**
- Clicked on **Update** in left navigation menu
- Selected **Updates** tab
- System checked for available updates

---

### 3. Verified Version Compatibility

**Important check before updating:**
- **Current vCenter version:** 8.0.X (initial deployment version)
- **Current ESXi version:** 8.0.X
- **Rule:** vCenter version must be equal to OR newer than ESXi version
- **Target update:** vCenter 8.0.X (latest available)

**Checked ESXi version:**
```bash
# From xubuntu-wan, SSH to ESXi host
ssh root@super-jgmtX.yourname.local

# Check version
vmware -v

# Example output: VMware ESXi 8.0 Update X build-XXXXXXX
```

---

### 4. Staged and Installed Updates

**In Update section of VAMI:**

#### Checked for Available Updates
- Clicked **Check Updates** button
- System queried VMware repository
- Available updates displayed with version numbers and descriptions

#### Staged the Update
- Reviewed available updates
- Selected latest 8.X update
- Clicked **Stage** button
- **Staging process began** (downloads update files)
  - Progress bar displayed
  - Time: ~5-10 minutes depending on update size

#### Installed the Update
- After staging completed, **Install** button became available
- Clicked **Install** button
- Read and accepted update confirmation
- **Update installation began** (~10-20 minutes)
  - Progress indicators shown
  - Services restarted automatically
  - ☕ Coffee break time

**Update process stages:**
```
1. Pre-update health check
2. Stopping vCenter services
3. Installing update packages
4. Post-update configuration
5. Restarting vCenter services
```

---

### 5. Verified Update Completion

**After update finished:**
- VAMI showed "Update successful" message
- System automatically restarted vCenter services

**Checked new version:**
- Navigated to **Summary** page in VAMI
- Verified new version displayed: vCenter 8.0.X (updated build number)

**Expected temporary issue:**
- When accessing vSphere Client immediately after update
- May see **"No healthy upstream"** error for a few minutes
- **Solution:** Wait 2-5 minutes for all services to fully start
- Refresh browser and try again

---

### 6. Verified vSphere Client Access Post-Update

**From xubuntu-wan web browser:**
```
https://vcenter.yourname.local/ui
```

**Login credentials:**
- **User name:** `administrator@vsphere.local`
- **Password:** [SSO admin password]

**Verification steps:**
- Successfully logged into vSphere Client
- All VMs visible in inventory
- ESXi host showing "Connected" status
- No critical alarms present

---

## Part 2: Time Synchronization Verification

### 7. Verified Time Sync on vCenter

**What you're doing:** Ensuring vCenter and Active Directory have synchronized time (critical for SSO)

**In VAMI (port 5480):**
- Navigated to **Time** section in left menu
- Verified current time settings
- Checked NTP configuration

**Expected configuration:**
- **Time synchronization mode:** NTP
- **NTP servers:** `pool.ntp.org` or `0.pool.ntp.org`
- **Time zone:** America/New_York (Eastern)

**If changes needed:**
- Clicked **Edit** in Time section
- Updated NTP servers
- Set correct time zone
- Saved configuration

---

### 8. Verified Time Sync on Active Directory

**From xubuntu-wan, SSH to dc1:**
```bash
ssh administrator@10.0.17.4
```

**Checked Windows Time Service (w32tm):**
```powershell
# Check current time configuration
w32tm /query /configuration

# Check time source
w32tm /query /source

# Display current status
w32tm /query /status

# Should show: pool.ntp.org or external NTP server
```

**Verified time sync status:**
```powershell
# Force time resync
w32tm /resync /rediscover

# Check if successful
w32tm /query /status /verbose
```

**Compared times:**
```powershell
# Display current time on DC
Get-Date

# From another terminal, check vCenter time via SSH
# ssh root@vcenter.yourname.local
# date
```

**Important:** Time difference should be less than 5 minutes for Kerberos authentication to work!

---

## Part 3: SSO (Single Sign-On) Integration

### 9. Accessed SSO Configuration in vSphere Client

**Logged into vSphere Client:**
```
https://vcenter.yourname.local/ui
```

**Navigated to SSO settings:**
- Clicked **Menu** (hamburger icon) in top-left
- Selected **Administration**
- In left sidebar, expanded **Single Sign On**
- Clicked **Configuration**

---

### 10. Added Active Directory Identity Source

**In Configuration page:**

#### Selected Identity Provider Tab
- Clicked **Identity Provider** tab
- Reviewed current identity sources
- Default source: `vsphere.local` (built-in SSO domain)

#### Added New Identity Source
- Clicked **Add** button (or **Add Identity Source**)
- Identity source wizard opened

#### Selected Identity Source Type
- **Type:** Selected **Active Directory (Integrated Windows Authentication)**
  - **Note:** In vCenter 8.0, IWA is still supported
  - Alternative: **Active Directory over LDAP** (requires more configuration)
- Clicked **Next**

#### Configured Active Directory Domain
- **Domain name:** `yourname.local`
- **Domain alias:** `YOURNAME` (NetBIOS name)
- **Username:** `yourname-adm@yourname.local`
  - This is your domain administrator account from Milestone 2.1
- **Password:** [Domain admin password]
- **Note:** Using named domain admin account, not built-in Administrator
- Clicked **Next**

#### Joined vCenter to Domain
- Wizard validated credentials
- System joined vCenter to Active Directory domain
- Process completed successfully
- Clicked **Finish**

---

### 11. Set Active Directory as Default Identity Source

**In Configuration page:**

- Located newly added identity source: `yourname.local`
- Right-clicked on `yourname.local` entry
- Selected **Set as Default Domain**
- Confirmed action
- Verified **Default** indicator appeared next to `yourname.local`

**Alternative method:**
- Selected `yourname.local` identity source
- Clicked **Actions** dropdown
- Selected **Set as Default**

---

### 12. Rebooted vCenter Server

**What you're doing:** Restarting vCenter to fully apply identity source changes

**From VAMI (port 5480):**
- Logged into `https://vcenter.yourname.local:5480`
- Clicked **Actions** menu in top-right
- Selected **Reboot**
- Confirmed reboot action
- **System rebooted** (~5-10 minutes)

**Waited for services to restart:**
- VAMI interface became unavailable during reboot
- After ~5-10 minutes, VAMI accessible again
- vSphere Client accessible after services fully started

---

### 13. Verified Identity Source Added Successfully

**After reboot, logged into vSphere Client:**
```
https://vcenter.yourname.local/ui
```

**Checked identity sources:**
- Navigated to **Menu → Administration → Single Sign On → Configuration**
- Clicked **Identity Provider** tab
- Verified `yourname.local` appeared in list
- Verified **Default** indicator present
- Checked connection status: **Active** or **Available**

---

### 14. Added Domain Admins to vCenter Administrators Group

**What you're doing:** Granting your AD Domain Admins group full vCenter administrative privileges

**In vSphere Client:**

#### Navigated to Access Control
- Clicked **Menu** (hamburger icon)
- Selected **Administration**
- In left sidebar, clicked **Access Control**
- Selected **Global Permissions**

#### Added Domain Admins Group
- Clicked **Add** button (plus icon)
- **Add Permission** dialog opened

**Configured permission:**

**Select domain:**
- In **Domain** dropdown at top of dialog
- **Selected:** `yourname.local`
- **Important:** Make sure you select YOUR domain, not `vsphere.local`

**Select user or group:**
- Clicked **Add** button in Users/Groups section
- Search dialog opened
- **Search for:** `Domain Admins`
- Selected **Domain Admins** group from results
- Clicked **Add**
- Clicked **OK** to close search

**Assign role:**
- In **Role** dropdown, selected **Administrator**
- **Checked:** "Propagate to children" (if available)
- Clicked **OK**

**Verified addition:**
- Domain Admins group appeared in Global Permissions list
- Role shown as: Administrator
- Principal shown as: `yourname.local\Domain Admins`

---

### 15. Tested SSO Login with Domain Admin Account

**Logged out of vSphere Client:**
- Clicked username in top-right corner
- Selected **Sign Out**

**Logged back in with domain credentials:**
```
https://vcenter.yourname.local/ui
```

**Login screen changes:**
- **Domain dropdown** now visible (if not, click domain selector)
- Selected domain: `yourname.local`

**Login credentials:**
- **User name:** `yourname-adm` (without @domain, domain selected from dropdown)
  - OR: `yourname-adm@yourname.local` (full UPN)
- **Password:** [Domain admin password]

**Alternative UPN format:**
- Some interfaces require: `yourname.local\yourname-adm` (NetBIOS format)

**Verified successful login:**
- vSphere Client loaded with full administrative access
- Username in top-right showed: `yourname-adm@yourname.local`
- All administrative functions accessible
- No permission errors

---

## Configuration Summary

### vCenter Update Details
| Parameter | Value |
|-----------|-------|
| **Pre-Update Version** | vCenter 8.0.X (initial) |
| **Post-Update Version** | vCenter 8.0.X (latest) |
| **Update Method** | VAMI Stage & Install |
| **Update Duration** | 10-20 minutes |
| **Compatibility** | vCenter ≥ ESXi version |

### SSO Configuration Details
| Parameter | Value |
|-----------|-------|
| **Identity Source Type** | Active Directory (IWA) |
| **Domain Name** | yourname.local |
| **Domain Alias** | YOURNAME |
| **Default Domain** | yourname.local |
| **Admin Group** | Domain Admins |
| **vCenter Role** | Administrator |

### Time Synchronization
| System | NTP Source | Time Zone |
|--------|-----------|-----------|
| **vCenter** | pool.ntp.org | America/New_York |
| **dc1 (AD)** | pool.ntp.org | Eastern Time |
| **ESXi Host** | pool.ntp.org | UTC/Local |

---

## Important Notes

### Identity Source Type Options

**Active Directory (Integrated Windows Authentication - IWA):**
- ✅ Easier to configure
- ✅ Uses native Windows authentication
- ⚠️ May be deprecated in future versions (but still supported in 8.0)
- Configuration: Domain name, domain alias, credentials

**Active Directory over LDAP:**
- ✅ More flexible and future-proof
- ⚠️ Requires additional configuration
- Configuration needs:
  - Primary LDAP server URL: `ldap://dc1.yourname.local:389`
  - Base DN for users: `CN=Users,DC=yourname,DC=local`
  - Base DN for groups: `CN=Users,DC=yourname,DC=local`
  - Domain name: `yourname.local`
  - Bind credentials: `CN=yourname-adm,CN=Users,DC=yourname,DC=local`

### Time Synchronization Critical for SSO
- Kerberos authentication requires time sync within 5 minutes
- Both vCenter and AD must sync to same NTP source
- Time skew causes authentication failures
- Always verify time sync before troubleshooting SSO issues

### Permission Propagation
- Global permissions apply to all objects in vCenter
- Domain Admins have full administrative rights
- Individual users can be added with granular permissions
- Best practice: Use AD groups rather than individual users

---

## Troubleshooting Notes

### Update Issues

**Problem:** "No healthy upstream" after update
```
Solution:
- Wait 5 minutes for all services to start
- Clear browser cache
- Try accessing VAMI (port 5480) first
- Restart vCenter services if needed:
  - VAMI → Services → Restart All
```

**Problem:** Update fails or gets stuck
```
Solution:
- Check VAMI logs: Logs → System → Updates
- Verify disk space: Summary → Storage
- Ensure vCenter has internet connectivity
- Try staging update again
```

**Problem:** vCenter version older than ESXi
```
Solution:
- This is not supported
- Always update vCenter first, then ESXi
- Update vCenter to match or exceed ESXi version
```

---

### SSO Integration Issues

**Problem:** "Failed to join domain" error
```bash
Solution:
1. Verify DNS resolution from vCenter
   ssh root@vcenter.yourname.local
   nslookup dc1.yourname.local
   nslookup yourname.local

2. Check time synchronization
   date
   # Compare with: ssh administrator@dc1 "Get-Date"

3. Verify credentials are correct
   - Use full UPN: yourname-adm@yourname.local
   - Ensure account is in Domain Admins group

4. Check firewall allows traffic
   - vCenter needs to reach DC on ports 389, 636, 88, 464
```

**Problem:** Domain not appearing in login dropdown
```
Solution:
- Verify identity source is set as default
- Clear browser cache and cookies
- Try different browser
- Reboot vCenter after adding identity source
- Check Configuration → Identity Provider shows "Active" status
```

**Problem:** "Access denied" after SSO login
```
Solution:
- Verify Domain Admins added to Administrators group
- Check correct domain selected: yourname.local (not vsphere.local)
- Ensure "Propagate to children" enabled
- Log out and back in after permission changes
```

**Problem:** Time synchronization issues
```powershell
# On DC (dc1):
w32tm /query /status

# If not synced:
w32tm /resync /rediscover

# Verify NTP server configured:
w32tm /query /configuration

# On vCenter (via VAMI):
# Check Time settings show NTP enabled and syncing
```

**Problem:** Cannot find Domain Admins group
```
Solution:
- Verify correct domain selected in dropdown
- Check spelling: "Domain Admins" (exact match)
- Search with wildcard: *admin*
- Verify identity source connection active
- Test with specific user first: yourname-adm
```

---

## Verification Commands

### Verify vCenter Version
**From VAMI:**
- Summary page shows version: 8.0.X with build number

**From vSphere Client:**
```
Menu → Administration → System Configuration → Nodes
Click on vcenter node → Summary tab
Version displayed: VMware vCenter Server 8.0.X Build XXXXXXX
```

### Verify SSO Configuration
**From vSphere Client:**
```
Menu → Administration → Single Sign On → Configuration
Identity Provider tab:
- vsphere.local (local)
- yourname.local (Active Directory - Default)
```

### Verify Domain Admin Access
**From vSphere Client:**
```
Menu → Administration → Access Control → Global Permissions
Should show: yourname.local\Domain Admins with Administrator role
```

### Verify Time Synchronization
```bash
# From xubuntu-wan:

# Check vCenter time
ssh root@vcenter.yourname.local date

# Check DC time
ssh administrator@dc1.yourname.local "Get-Date"

# Times should be within seconds of each other
```

---

## Deliverable 1: Update Verification

### Required Screenshot(s) Must Show:
1. **vCenter Summary Page (from VAMI):**
   - Navigate to: `https://vcenter.yourname.local:5480`
   - Click **Summary** in left navigation
   - Screenshot should capture:
     - vCenter version: **8.0.X** (must show updated version)
     - Build number
     - Current status: Running
     - System health: All green/healthy

2. **Alternative - vSphere Client Version:**
   - Navigate to: Menu → Administration → System Configuration → Nodes
   - Click on vcenter node
   - Summary tab showing version 8.0.X

**Documentation:**
- Before update version number
- After update version number
- Update duration
- Any issues encountered and resolution

---

## Deliverable 2: SSO Integration Verification

### Required Video Demonstration Must Show:

#### 1. Logged In with Domain Admin Account
**Show login screen:**
- Username field showing: `yourname-adm@yourname.local`
- Domain dropdown showing: `yourname.local`

**Show logged-in interface:**
- Top-right corner displays: `yourname-adm@yourname.local`
- Full administrative access visible

#### 2. Active Directory Identity Source
**Navigate to:**
```
Menu → Administration → Single Sign On → Configuration → Identity Provider
```

**Show:**
- `yourname.local` identity source listed
- **Default** indicator next to `yourname.local`
- Connection status: **Active** or **Available**
- Identity source type: Active Directory (Integrated Windows Authentication)

#### 3. Domain Admins Permission
**Navigate to:**
```
Menu → Administration → Access Control → Global Permissions
```

**Show:**
- `yourname.local\Domain Admins` in permissions list
- Role: **Administrator**
- Propagate enabled (if shown)

#### 4. Updated vCenter Version
**Show summary page:**
- vCenter version 8.0.X (updated)
- Build number visible
- Current date/time for timestamp

#### 5. Tech Journal Walkthrough (Quick Review)
**Walk through documented steps:**
- Update process commands/screenshots
- SSO configuration steps
- Time synchronization verification
- Troubleshooting steps taken (if any)
- Lessons learned

### Video Requirements:
- Clear screen capture (1080p preferred)
- Audio narration explaining each step (optional but helpful)
- Length: 3-5 minutes
- Format: MP4, AVI, or link to YouTube/Google Drive
- Ensure all required elements visible

---

## Grading Criteria

### Requirements for Completion:
- ✅ vCenter updated to latest 8.0.X version
- ✅ Screenshot showing updated vCenter version
- ✅ Active Directory identity source added successfully
- ✅ `yourname.local` set as default domain
- ✅ Domain Admins added to vCenter Administrators
- ✅ Successfully logged in with domain admin account
- ✅ Video demonstration showing all SSO components
- ✅ Comprehensive tech journal documentation
- ✅ Professional and organized documentation

### Documentation Must Include:
- Update process with version numbers
- SSO configuration steps with screenshots
- Time synchronization verification
- PowerShell/CLI commands used
- Identity source configuration details
- Permission assignments
- Troubleshooting steps (if any issues encountered)
- Chronological diary of work completed

---

## Key Learning Points

### vCenter Updates
- Importance of version compatibility (vCenter ≥ ESXi)
- Using VAMI for appliance management
- Update staging and installation process
- Service restart timing and "no healthy upstream" behavior

### SSO Integration
- Benefits of centralized authentication
- Active Directory integration methods (IWA vs. LDAP)
- Time synchronization critical for Kerberos
- Group-based permission management
- Domain selection in multi-domain environments

### Best Practices
- Always update vCenter before ESXi hosts
- Verify time sync before SSO configuration
- Use AD groups for permission management
- Document all administrative credentials
- Test SSO login immediately after configuration
- Maintain separate local administrator access for emergencies

---

## Next Steps

After completing this milestone, you will have:
- Updated vCenter infrastructure
- Integrated with Active Directory for centralized authentication
- Ability to manage vCenter using domain credentials
- Foundation for deploying additional domain-joined systems

**Future work may include:**
- Adding ESXi hosts to domain
- Configuring additional identity sources
- Implementing role-based access control (RBAC)
- Deploying domain-joined virtual machines
- Advanced vCenter configuration and optimization