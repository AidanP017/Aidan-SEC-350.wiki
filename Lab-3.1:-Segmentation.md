# Purpose
In this lab, we segmented our network by adding a new firewall and network, which will replace Log01 as a new server.

![image](https://github.com/user-attachments/assets/e2089cec-4fcd-4c85-a315-2ce6d7b76b71)
***
# WKS01 Configuration
To start, make sure that WKS01 is connected to the LAN before booting.

![image](https://github.com/user-attachments/assets/6f1ac612-3ae3-469f-821f-d5afca94c8ca)

Power on the VM and create a named user. Add them to the local administrators group.

1. Go to **Add, edit, or remove other users**.
2. Under **Other Users**, click **Add someone else to this PC**.
3. Name the user, create a password, and set up security questions.
4. Once the new user is created, select it and click **Change account type**.
5. In the dropdown box, change the account type from **Standard User** to **Administrator**.

Next, change the hostname for the VM.

1. Go to **Settings > System > About**.
2. Click **Rename this PC**.
3. Enter the new hostname.
4. Restart your VM.

Then, configure the network information for the VM.

1. Go to **Settings > Network & Internet**.
2. Click **Change adapter options**.
3. Right-click on your network (Ex: Ethernet0) and select **Properties**.
4. Select **Internet Protocol Version 4 (TCP/IPv4)** and click on **Properties**.
5. Enter the desired IP address, subnet mask, default gateway, and DNS information.
6. Click **OK** once done.

You can now run the following commands to verify connectivity.

![image](https://github.com/user-attachments/assets/53fda0f5-e525-4801-8196-c54789bb2cf8)

You should also be able to access the DMZ-based web server on web01 from wks01. 
***
# FW-MGMT Configuration
Next, a new VM was configured. FW-MGMT will separate the main LAN production network from the systems used by administrators to manage this network (MGMT).

To start, make sure that FW-MGMT is connected to the LAN and MGMT network adapters.

![image](https://github.com/user-attachments/assets/8c3d84ce-ef9c-4a51-85b5-c6ebb66d2805)

Boot up the VM and set the system hostname.

```
configure
set system host-name fw-mgmt-aidan
commit
save
exit
```

Then set the descriptions for eth0 and eth1 for the LAN and MGMT networks.

```
configure
set interfaces ethernet eth0 description SEC350-LAN
set interfaces ethernet eth1 description SEC350-MGMT
commit
save
exit
```

Configure the IP addresses and subnet masks to associate with each network adapter.

```
configure
set interfaces ethernet eth0 address 172.16.150.3/24
set interfaces ethernet eth1 address 172.16.200.2/28
commit
save
exit
```

Running the command ```show interfaces``` will allow you to verify the established configurations.

![image](https://github.com/user-attachments/assets/5ecb8f97-26fb-4cc1-a9d4-9c98f4806dc4)

Set the default gateway and name server information.

```
configure
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set system name-server 172.16.150.2
commit
save
exit
```

This should allow you to ping google.com.

![image](https://github.com/user-attachments/assets/20611c2a-f673-43a1-aed2-fd0a463229f9)

Lastly, set up the DNS forwarding rule.

```
configure
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding system
commit
save
exit
```
***
# MGMT02 Configuration
Next was the configuration of MGMT02, a Windows server to be placed on our Management network.

![image](https://github.com/user-attachments/assets/f878d638-c4be-4818-8b8b-0639dc5da150)

Boot up the VM and first create a named administrative user.

1. Go to **Add, edit, or remove other users**.
2. Click **Add someone else to this PC**. This will take you to the **Local Users and Groups** page.
3. In the **Users** directory, right-click to add a new user.
4. Give it a username and password, then create the user.
5. Right-click the new user and go to **Properties**.
6. Under the **Member Of** tab, select **Add**.
7. Enter the object name ```Administrators```. Then click **Check Names**; it should recognize the **Administrators** group.
8. Click **OK**.
9. Click **Apply** and **OK**.

Change the hostname for the VM.

1. Go to **Settings > System > About**.
2. Click **Rename this PC**.
3. Enter the new hostname.
4. Restart your VM.

Lastly, configure the network information for the VM.

1. Go to **Settings > Network & Internet**.
2. Click **Change adapter options**.
3. Right-click on your network (Ex: Ethernet0) and select **Properties**.
4. Select **Internet Protocol Version 4 (TCP/IPv4)** and click on **Properties**.
5. Enter the desired IP address, subnet mask, default gateway, and DNS information.
6. Click **OK** once done.
***
# Additional FW01 Configurations
## NAT Source Rule from MGMT to WAN
On FW01, I created an NAT rule for traffic from the MGMT to the WAN network.

```
configure
set nat source rule 30 description "NAT FROM MGMT to WAN"
set nat source rule 30 outbound-interface eth0
set nat source rule 30 source address 172.16.200.0/28
set nat source rule 30 translation address masquerade
commit
save
```
## RIP Configuration
RIP was also enabled to simplify the routing from MGMT to LAN. Here, RIP was enabled on eth2(LAN) and advertised the DMZ Network.

```
configure
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29
commit
save
```
***
# Additional FW-MGMT Configurations
## RIP Configuration
On FW-MGMT, RIP was also configured in a similar manner but instead advertised the MGMT network.

```
configure
set protocols rip interface eth0
set protocols rip network '172.16.200.0/28'
commit
save
```

After completing these configurations, it should be possible to ping google.com on MGMT02.

![image](https://github.com/user-attachments/assets/a8dc7310-d208-4a99-beee-ff62f9baddf2)
***
# Jump (Wazuh) Configuration
After turning off Log01, connect Jump to the MGMT network and boot it. This VM will capture security relevant logs from systems that are configured.

First, I edited the **/etc/netplan/00-installer-config.yaml** file with the appropriate network information.

![image](https://github.com/user-attachments/assets/e87dc096-117e-493a-8f72-b0260b1a1db1)

Then I ran the command ```sudo netplan apply``` to apply the changes.

Next, I created a named user and added them to the sudoers group.

```
sudo adduser aidan
sudo adduser aidan sudo
```

Then I set the hostname: ```hostnamectl set-hostname wazuh-aidan```

From there, verify connectivity by pinging google.com and by ```curling``` your web server (Web01).

![image](https://github.com/user-attachments/assets/d807affe-4b37-4b8a-88e8-7f664b2d702d)
***
# Update Client Logging Configurations
## Web01
On Web01, remove the rsyslog drop-in configuration from **/etc/rsyslog.d**: ```sudo rm sec350.conf```
## FW01
Then on FW01, remove the syslog host (172.16.50.5) setting from the configurations.

```
configure
delete system syslog host 172.16.50.5 facility authpriv level info
commit
save
```

From there, open a SSH session for Jump (Wazuh) on MGMT01 and verify proper configurations by pinging google.com and performing the below ```tracepath``` command.

![image](https://github.com/user-attachments/assets/d6b5a57a-db14-4b28-a94f-94cb97c6aea7)

Then, open a SSH session for Web01 and you should be able to ping Jump (Wazuh).

![image](https://github.com/user-attachments/assets/d4a1f77b-c6c3-40b4-bf97-0c6b6ba5498d)
***
# Exporting the Firewall Configurations to GitHub
Finally, I exported the firewall configurations for FW01 and FW-MGMT as of the end of week 3.

On SSH sessions for both FW01 and FW-MGMT using MGMT01, enter the following command to obtain the desired information.

```show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"```

From there, you can either use Git or copy the contents to your GitHub page from your VM.

![image](https://github.com/user-attachments/assets/2bca9c2f-6e3f-4903-9e77-d936c140f76f)

![image](https://github.com/user-attachments/assets/e5dc1271-3f74-460c-9681-b59410b4f994)