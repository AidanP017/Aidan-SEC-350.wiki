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
# 