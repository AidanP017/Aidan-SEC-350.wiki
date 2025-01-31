# Purpose
TBA
***
# MGMT01 Setup
To start, update MGMT01 to be on your LAN network.

![image](https://github.com/user-attachments/assets/0068ab17-33f7-4298-8fa7-bb2b0a5609bb)

Power on the VM and configure the IP address and hostname using ```nmtui```.

Run the command ```ip a``` to verify your IP configurations.

Create a named user with the ```sudo adduser <username>``` command and configure sudo privileges with the ```sudo usermod -aG sudo <username>``` command.
***
# FW01 Configuration for MGMT01
## Source Rule
On FW01, create the source rule for MGMT01.

```
configure
set nat source rule 15 description "NAT FROM LAN to WAN"
set nat source rule 15 outbound-interface eth0
set nat source rule 15 source address 172.16.150.0/24
set nat source rule 15 translation address masquerade
commit
save
```

Run ```show nat source rule 15``` to display the rule.

![image](https://github.com/user-attachments/assets/1f92853a-e07f-4bcb-86a0-9574957d6d01)

## DNS Forwarding
Then, configure DNS forwarding for MGMT01.

```
configure
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
set service dns forwarding system
commit
save
```

Restart MGMT01 and you should now have network connectivity.
***
# Setting Up Google Remote Desktop for MGMT01
On MGMT01, set up Google Remote Desktop for accessing the VM.

Navigate to https://remotedesktop.google.com/headless and download the .deb file for Debian systems.

On another computer, navigate to the same page and proceed through the button prompts: Begin > Next > Authorize.

Back on MGMT01, open a terminal and navigate to the Downloads directory. Then enter the command provided to you on the other computer and set up a PIN.

![image](https://github.com/user-attachments/assets/e5729b43-2468-4320-8e1e-afa9ee93047b)

On https://remotedesktop.google.com/access, MGMT01 should show up in the list of remote devices. Log out of the VM.

![image](https://github.com/user-attachments/assets/4babdb6e-ee6b-4a2e-ab4f-cf3675fb799d)

On the other computer, access MGMT01 and enter the PIN you created. Choose the default XSession and enter your administrative password if asked.

From there, you should have remote access to MGMT01.

![image](https://github.com/user-attachments/assets/ac40c513-4471-4eef-b404-e4f4fa88ca8c)

Open a terminal and SSH into Log01. Make sure that your VM is on.

![image](https://github.com/user-attachments/assets/83e97f8a-3d4b-4e2b-acdd-4d24b633e3dc)
***
