# 7.1 - Create a Rocky Base VM
- Download [Rocky Linux 9.1 Minimal ISO](https://dl.rockylinux.org/vault/rocky/9.1/isos/x86_64/).
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/6b6d5d30-aa71-46d9-8a51-f737bd374315" />

- Create a new VM 
  - name it rocky.base
  - thin provisioning
  - set to 480 WAN
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/cf41b8a6-011f-459d-bc9a-28f889eb67a2" />
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/8822dbfa-0ab9-4aea-802f-c112eec370e5" />
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/144600e7-2f26-4675-a3cd-b4de48d8d19f" />

- Install Rocky Linux with minimal packages.
  - create new admin user
  - set correct storage for install
  - Click "Done" & "Install"

- Run the sysprep script provided in the course material.


# 7.2 DHCP on blue fw & static route on 480-fw
- On 480-fw: `set protocol static route 10.0.5.0/24 next-hop 10.0.17.200`
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/47b40deb-de09-4088-a240-ee0fc1996ea0" />
