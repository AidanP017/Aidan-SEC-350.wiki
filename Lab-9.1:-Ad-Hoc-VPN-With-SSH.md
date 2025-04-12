# Purpose
In this lab, we enabled Remote Desktop Protocol (RDP) on MGMT02 as well as created DMZ to LAN and LAN to MGMT firewall rules to ensure connectivity for RDP to connect to MGMT02 by invoking an SSH connection from Traveler to Jump.
***
# Enabling RDP on MGMT02
First, make sure RDP is enabled on MGMT02. This will ensure that you can establish the desired connectivity.

On MGMT02, open **Server Manager** and go to the **Local Server** tab. Under the **Properties** tab for MGMT02, click on **Disabled** next to **Remote Desktop**.

In the **System Properties** tab that pops up, choose **Allow remote connections to this computer** and apply the changes. Then click **OK**.

![image](https://github.com/user-attachments/assets/e060b950-ba33-4a23-a44e-79ca2117bf62)
***
# Additional Edge02 Configurations
## DMZ to LAN Firewall and NAT Rules
On Edge02, create firewall and NAT source rules that allows RDP traffic from the DMZ to LAN networks.

```
configure
set firewall name DMZ-to-LAN rule 10 action 'accept'
set firewall name DMZ-to-LAN rule 10 description 'RDP connectivity'
set firewall name DMZ-to-LAN rule 10 destination address '172.16.150.3'
set firewall name DMZ-to-LAN rule 10 destination port '3389'
set firewall name DMZ-to-LAN rule 10 protocol 'tcp'
set nat destination rule 30 inbound-interface 'eth0'
set nat destination rule 30 translation address '172.16.150.3'
set nat destination rule 30 protocol 'tcp'
set nat destination rule 30 translation port '3389'
set nat destination rule 30 destination port '3389'
commit
save
```
***
# 