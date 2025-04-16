# Purpose
For this group project, the goal was to administer network access to MGMT02 via an RDP session by deploying a VPN solution. For the purposes of this project, Wireguard was the VPN deployed to our Jump box (Log01).
***
# Process #1: Additional Firewall Rules
On Edge02, firewall and NAT rules were added that ensured traffic originating from Wireguard was permitted from the WAN network to Log01.

```
configure
set firewall name WAN-to-DMZ rule 30 action 'accept'
set firewall name WAN-to-DMZ rule 30 description 'Allow traffic to Log01'
set firewall name WAN-to-DMZ destination address '172.16.50.4'
set firewall name WAN-to-DMZ destination port '51820'
set firewall name WAN-to-DMZ protocol udp
```

> [!Note]
Port 51820 is associated with Wireguard.

```
set nat destination rule 40 inbound-interface 'eth0'
set nat destination rule 40 description 'Wireguard'
set nat destination rule 40 destination port '51820'
set nat destination rule 40 translation address '172.16.50.4'
set nat destination rule 40 translation port '51820'
set nat destination rule 40 protocol udp
commit
save
```
***
# Process 2: Additional Port Configuration
On Log01, 51820 was added as a port for accessibility on its firewall.

```
firewall-cmd --add-port=51820/udp --permanent
firewall-cmd --reload
```

The command ```firewall-cmd --list-all``` was executed to verify that the port was added.

![image](https://github.com/user-attachments/assets/da7eb029-d394-4ccb-9e68-aa0bc823086f)
***
