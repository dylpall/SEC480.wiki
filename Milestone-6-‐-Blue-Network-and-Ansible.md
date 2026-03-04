# Milestone 6 - Blue Network and vyos Provisioning with Ansible

### Network Functions

```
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
```
# Test with powered-on VM
Get-480IP -VMName "xubuntu-wan"
```

---

### Cloned vyos Firewall for Blue Network

**From PowerShell:**
```
# Ensure module loaded
Import-Module ./480-utils.psm1 -Force

# Clone vyos-base to create blueX-fw (replace X with your super number)
FullClone -selected_vm $selectedVM -selected_datastore $selectedDatastore
```

**Verified creation:**
```
# Check VM exists
Get-VM -Name "blue23-fw"
```

---

### Tested VM Management Functions

**From PowerShell:**
```
# Reload module
Import-Module ./480-utils.psm1 -Force

# 1: Start VM
Start-480VM -VMName "blue1-fw"

# 2: Get IP of started VM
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
```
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

### Test Ansible
```
ansible vyos -m ping -i ./inventories/fw-blue23-vars.txt --user vyos --ask-pass
```

---

## Troubleshooting

**Problem:** New-Network fails with "switch already exists"
```
Solution:
# Check existing switches
Get-VirtualSwitch

# Remove old switch if needed
Get-VirtualSwitch -Name "Blue1" | Remove-VirtualSwitch -Confirm:$false

# Recreate
New-480Network -SwitchName "BlueX"
```

**Problem:** Get-IP kept returning null
```
Solution:
# Verify VM is powered on
Get-VM -Name "vm-name" | Select PowerState
```

**Problem:** Set-Network fails
```
Solution:
# Verify network exists
Get-VirtualPortGroup -Name "Blue1"

# Check adapter count
Get-NetworkAdapter -VM "vm-name"

# Use correct adapter number
Set-480Network -VMName "vm-name" -NetworkName "Blue23-lan" -AdapterNumber 2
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


# Milestone 6.4 Vyos Config

Create a similar structure to Devin's video [here](https://drive.google.com/file/d/14vVMIAGvewJROaTGh6xgG-c7wBc7-h8F/view?usp=sharing).

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/7943ce33-d804-4c5a-89e3-d4f2e472cf26" />

Next, run `show config` on your blue-fw VM. Copy the output and create a `config.boot.j2` file with it. This is going to be your jinja template. I had to change the variables to match the contents of fw-blueX-vars.txt. So `config.boot.j2` will look similar to this:
```
interfaces {
    ethernet eth0 {
        address {{ wan_ip }}/24
    }
    ethernet eth1 {
        address {{ lan_ip }}/24
    }
    loopback lo {
    }
}
nat {
    source {
        rule 10 {
            outbound-interface eth0
            source {
                address {{ lan }}
            }
            translation {
                address masquerade
            }
        }
    }
}
protocols {
    static {
        route 0.0.0.0/0 {
            next-hop {{ gateway }} {
            }
        }
    }
}
service {
    dns {
        forwarding {
            allow-from {{ lan }}/24
            listen-address {{ lan_ip }}
            system
        }
    }
    ssh {
        listen-address 0.0.0.0
    }
}
system {
    config-management {
        commit-revisions 100
    }
    conntrack {
        modules {
            ftp
            h323
            nfs
            pptp
            sip
            sqlnet
            tftp
        }
    }
    console {
        device ttyS0 {
            speed 115200
        }
    }
    host-name {{ hostname }}
    login {
        user vyos {
            authentication {
                encrypted-password {{ password_hash }}
            }
        }
    }
    name-server {{ nameserver }}
    ntp {
        server time1.vyos.net {
        }
        server time2.vyos.net {
        }
        server time3.vyos.net {
        }
    }
    syslog {
        global {
            facility all {
                level info
            }
            facility protocols {
                level debug
            }
        }
    }
}
```

Then create a `vyos-config.yml` file that should look like this:
```
- name: vyos network config
  hosts: vyos
  vars_prompt:

  - name: password
    prompt: Enter your new vyos password
    private: true
  tasks:
    - name: Set the password hash fact
      set_fact:
        password_hash: "{{ password | password_hash('sha512') }}"
    - name: load vyos config from template
      become: yes
      template:
        src: /home/dylan/SEC480/ansible/files/vyos/config.boot.j2
        dest: /config/config.boot
        mode: "0775"
        owner: root
        group: vyattacfg
    - name: bounce and end
      become: yes
      shell: nohup bash -c "/usr/bin/sleep 10 && /usr/sbin/shutdown -r now" &
```

After that is setup you can test the playbook with command: `ansible-playbook -i inventories/fw-blue23-vars.txt --user vyos --ask-pass vyos-config.yml`

In the end it should look like this:

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/e6542c9c-3fd7-45bc-bd91-f9beb49de00d" />

It may take awhile to change the IP but you should have a new IP now:

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/30f75061-85ec-44dc-923e-2cca883ece36" />

And you can successfully SSH

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/dbf7860f-b7ee-4c0b-a2c2-f75b6ad2d6f1" />
