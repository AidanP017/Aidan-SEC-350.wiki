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

## Step 2: Allowing http Inbound
Next, I allowed http traffic from the WAN to the DMZ-based Web01. First, I modified NAT source rule 10 on FW01.

```
set firewall name WAN-to-DMZ rule 10 action 'accept'
set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall name WAN-to-DMZ rule 10 destination port 80
set firewall name WAN-to-DMZ rule 10 protocol tcp  
set firewall name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"
commit
save
```

If I attempt to connect to Web01 via http, this should still fail.

![image](https://github.com/user-attachments/assets/6281c02a-8f98-40c1-a60a-8d8f2ef08c01)

You will see something like this on FW01 when re-running the ```tail -f /var/log/messages | grep WAN``` command.

![image](https://github.com/user-attachments/assets/1b7f7c26-ec5d-4b07-ba73-93d477e2bfe4)

## Step 3: Reestablishing Connections
To reestablish these connections, I had to update my DMZ-to-WAN firewall rule to re-allow all connections.

```
set firewall name DMZ-to-WAN rule 1 action 'accept'	
set firewall name DMZ-to-WAN rule 1 state establish 'enable'
commit
save
```

On Web01, navigate to the **/var/www/html** directory for your Apache server. Then edit the **index.html** to include your hostname. If not file is present, create it.

```
cd /var/www/html
sudo vi index.html
```

![image](https://github.com/user-attachments/assets/a106078e-0420-4bc3-84e0-2e384e3d5b83)

After doing this, restart Apache and navigate to Web01's IP address from a browser on RW01.

![image](https://github.com/user-attachments/assets/c236a5f8-3039-4fbd-bcd2-f30256752e40)

## Step 4: DMZ and LAN Traffic Firewalls
Next, I created and linked default firewalls for LAN and DMZ to the zone policies.

```
configure
set firewall name LAN-to-DMZ default-action drop
set firewall name DMZ-to-LAN default-action drop
set firewall name LAN-to-DMZ enable-default-log 
set firewall name DMZ-to-LAN enable-default-log
set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN 
set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ 
commit
save
```

## Step 5: Wassup with Wazuh?
Now, I had to figure out why Wazuh traffic was not operational between the DMZ and LAN (actually the MGMT network).

Examine the logs for any drop messages for TCP ports 1514 or 1515.

![image](https://github.com/user-attachments/assets/c258eaad-46ef-403d-9786-96e2cba2b480)

## Step 6: Allowing Wazuh Agent Communications
Create a firewall rule that allows TCP ports 1514 and 1515 through the DMZ-to-LAN firewall.

```
configure
set firewall name DMZ-to-LAN rule 25 action 'accept'
set firewall name DMZ-to-LAN rule 25 destination address '172.16.200.10'
set firewall name DMZ-to-LAN rule 25 destination port 1514,1515
set firewall name DMZ-to-LAN rule 25 protocol tcp  
set firewall name DMZ-to-LAN rule 25 description "Wazuh agent communications with Wazuh server"
commit
save
```

## Step 7: Re-Allowing Established Wazuh Traffic
Look for LAN-to-DMZ traffic that has been dropped and involves SPT=1514 or 1515; this represents a TCP connection. Re-allow established traffic back through the LAN-to-DMZ firewall.

![image](https://github.com/user-attachments/assets/7f63e425-77f8-48af-a78b-6d8a6c33f531)

```
configure
set firewall name LAN-to-DMZ rule 1 action 'accept'
set firewall name LAN-to-DMZ rule 1 state establish 'enable'
commit
save
```

![image](https://github.com/user-attachments/assets/3f0459b1-345e-4493-bf79-cdeca3d0a261)

## Step 8: Configuring the LAN-to-WAN Firewall
Next, I created a default LAN to WAN firewall and associated it with the proper zone policy.

```
configure
set firewall name LAN-to-WAN default-action drop
set firewall name LAN-to-WAN enable-default-log
set firewall name LAN-to-WAN rule 1 action 'accept'
set zone-policy zone WAN from LAN firewall name LAN-to-WAN
commit
save
```

## Step 9: Configuring the WAN-to-LAN Firewall
After this, I created a default WAN to LAN firewall and also associated it with the appropriate zone policy.

```
configure
set firewall name WAN-to-LAN default-action drop
set firewall name WAN-to-LAN enable-default-log
set firewall name WAN-to-LAN rule 10 action 'accept'
set firewall name WAN-to-LAN rule 10 state established 'enable'
set firewall name WAN-to-LAN rule 10 state related 'enable'
set zone-policy zone LAN from WAN firewall name WAN-to-LAN
commit
save
```

Verify connectivity by browsing to champlain.edu from WKS01.

![image](https://github.com/user-attachments/assets/1942baae-c73e-4488-ad7d-19c65fcf8d02)

## Step 10: Configuring the LAN to DMZ Firewall
Now, I created a firewall and assigned it to the appropriate zone policy to allow WKS01 to browse to Web01 and MGMT01 to SSH into anything on the DMZ network.

```
configure
set firewall name LAN-to-DMZ rule 10 action 'accept'
set firewall name LAN-to-DMZ rule 10 source address '172.16.150.0/24'
set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall name LAN-to-DMZ rule 10 protocol tcp
set firewall name LAN-to-DMZ rule 10 destination port 80
commit
save
```

```
set firewall name LAN-to-DMZ rule 20 action 'accept'
set firewall name LAN-to-DMZ rule 20 source address '172.16.150.10'
set firewall name LAN-to-DMZ rule 20 destination address '172.16.50.0/29'
set firewall name LAN-to-DMZ rule 20 protocol tcp
set firewall name LAN-to-DMZ rule 20 destination port 22
commit
save
```

## Step 11: Configuring the DMZ to LAN Firewall
Create the DMZ to LAN firewall and configure it accordingly to allow established traffic back through.

```
configure
set firewall name DMZ-to-LAN rule 1 action 'accept'
set firewall name DMZ-to-LAN rule 1 state establish 'enable'
set firewall name DMZ-to-LAN rule 1 state related 'enable'
commit
save
```

Verify connectivity by navigating to Web01's IP address on WKS01.

![image](https://github.com/user-attachments/assets/269aa33b-dfcf-45c4-906e-3b5c8edc0cd4)

Attempt a failed SSH login to Web01 from MGMT01 and verify its occurrence from the Wazuh dashboard.

![image](https://github.com/user-attachments/assets/bdc12449-7a71-4bb7-bac8-c61f32a5bf73)
***
# Task 2: Configuring FW-MGMT
For this task, I used the previous techniques to handle configurations of FW-MGMT.

## Step 1: Configuring the LAN-to-MGMT Firewall
First, I created the LAN-to-MGMT firewall.

```
configure
set zone-policy zone LAN interface eth0
set zone-policy zone MGMT interface eth1
set firewall name LAN-to-MGMT default-action drop
set firewall name LAN-to-MGMT enable-default-log
```

Then I configured the following properties:

* Allow TCP ports 1514 and 1515 from the LAN to Wazuh server.

```
set firewall name LAN-to-MGMT rule 10 action 'accept'
set firewall name LAN-to-MGMT rule 10 destination address '172.16.200.10'
set firewall name LAN-to-MGMT rule 10 protocol tcp
set firewall name LAN-to-MGMT rule 10 destination port 1514,1515
```

* Allow TCP port 443 from MGMT01 on the LAN to Wazuh server.

```
set firewall name LAN-to-MGMT rule 20 action 'accept'
set firewall name LAN-to-MGMT rule 20 destination address '172.16.200.10'
set firewall name LAN-to-MGMT rule 20 protocol tcp
set firewall name LAN-to-MGMT rule 20 destination port 443
```

* Allow TCP port 22 from MGMT01 on the LAN to Wazuh server.

```
set firewall name LAN-to-MGMT rule 30 action 'accept'
set firewall name LAN-to-MGMT rule 30 destination address '172.16.200.10'
set firewall name LAN-to-MGMT rule 30 protocol tcp
set firewall name LAN-to-MGMT rule 30 destination port 22
```

* Allow established traffic back through the related firewall.

```
set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT
set firewall name LAN-to-MGMT rule 1 action 'accept'
set firewall name LAN-to-MGMT rule 1 state established 'enable'
commit
save
```

## Step 2: Configuring the MGMT-to-LAN Firewall
Lastly, I created the MGMT-TO-LAN firewall.

```
configure
set firewall name MGMT-to-LAN default-action drop
set firewall name MGMT-to-LAN enable-default-log
```

Then I configured the following properties:

* Allow MGMT to initiate any connection to the LAN.

```
set firewall name MGMT-to-LAN rule 10 action 'accept'
set firewall name MGMT-to-LAN rule 10 destination address '172.16.150.0/24'
```

* Allow MGMT to initiate any connection to the DMZ.

```
set firewall name MGMT-to-LAN rule 20 action 'accept'
set firewall name MGMT-to-LAN rule 20 destination address '172.16.50.0/29'
```

* Allow established traffic back again.

```
set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN
set firewall name MGMT-to-LAN rule 1 action 'accept'
set firewall name MGMT-to-LAN rule 1 state established 'enable'
commit
save
```

In order to refresh connections, I needed to run these commands on both firewall VMs.

```
sudo conntrack -F
sudo reboot
```

## Connectivity Testing
If the above configurations were performed correctly, MGMT02 should be able to connect to the DMZ network referencing the below screenshots.

* ```wget``` command to access Web01

![image](https://github.com/user-attachments/assets/b652623c-7d54-4ed4-8c77-ea742e1e5b54)

* ```ping``` command to communicate with MGMT01 but not outside sources like champlain.edu.

![image](https://github.com/user-attachments/assets/da71bd05-fa71-4d5f-bbf4-c034e976d532)

Our firewalls and zones can also be checked on FW-MGMT to verify connectivity.

* ```show zone``` command

![image](https://github.com/user-attachments/assets/7b874d1b-e299-45d5-b99c-a43aac3d1a59)

* ```show firewall name LAN-to-MGMT``` command

![image](https://github.com/user-attachments/assets/0e04bbbd-ab0a-4687-a1ab-15351b4a43ad)

* ```show firewall name MGMT-to-LAN``` command

![image](https://github.com/user-attachments/assets/8646ec1d-0574-4d71-a7f4-4374dd62b132)

Lastly, run an SSH test from MGMT01 on Web01 indicating it as a test. Check the **Security Events** tab of your Wazuh dashboard to verify your logs.

![image](https://github.com/user-attachments/assets/c12e7647-5e59-45f7-847b-5fcffa5937da)

Running SSH sessions from MGMT01 to FW01 (172.16.150.2) and FW-MGMT (172.16.150.3), I made sure to copy my current firewall configurations to GitHub.
***
# Troubleshooting
One issue that I encountered was that I was initially unable to use the ```wget``` command to access Web01 on MGMT02. The reason for this error was because I did not configure any NAT source rules on FW-MGMT.

To resolve this issue, I ran the following commands and created an NAT source rule for traffic from the MGMT to LAN networks on FW-MGMT.

```
configure
set protocols static route 172.16.50.0/29 next-hop 172.16.150.2
set nat source rule 10 description "NAT FROM MGMT to LAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.200.0/28
set nat source rule 10 translation address masquerade
commit
save
```