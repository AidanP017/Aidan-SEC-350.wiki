# Purpose
In this lab, we disabled and managed traffic between the LAN, DMZ, WAN, and MGMT networks.
***
# Prerequisites
Before proceeding with the lab, I needed to verify that the following tasks could be accomplished.

* A successful ping from RW01 to Web01

![image](https://github.com/user-attachments/assets/0860edc4-ae5b-429c-b4ab-17fa13b301ed)

* RW01 can browse to Web01

![image](https://github.com/user-attachments/assets/27dbbdd0-e16e-4585-935e-364575e6cbe3)

* WKS01 can browse to Web01

![image](https://github.com/user-attachments/assets/7888d73c-16df-44e1-b3dc-322171fcdb11)

* WKS01 can browse to Wazuh

![image](https://github.com/user-attachments/assets/79b42ac7-91d5-4313-80eb-ce123fe716b4)

* A successful ping from Web01 to Wazuh

![image](https://github.com/user-attachments/assets/ac2ba461-51ab-420b-8d59-4b8aee77d5fb)
***
# Task 1: Configuring FW01
## Step 1: WAN and DMZ Firewall Zones
To start with Task 1, create and link the firewall rules to the appropriate interfaces.

```
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2
commit
save
```

Next, specify the firewall zone names.

```
set firewall name WAN-to-DMZ default-action drop
set firewall name DMZ-to-WAN default-action drop
set firewall name WAN-to-DMZ enable-default-log 
set firewall name DMZ-to-WAN enable-default-log
```

Then, assign the firewalls to the zones.

```
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN 
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ 
commit
save
```

Attempt to ping Web01 from RW01. It should fail.

![image](https://github.com/user-attachments/assets/562b785f-f587-414d-90e8-d5482caedafc)

Now, run the command ```tail -f /var/log/messages | grep WAN``` on FW01 and reattempt the same ping. You should get a similar failed message.

![image](https://github.com/user-attachments/assets/4d83ff66-69b1-441a-a0a8-b754373006d7)