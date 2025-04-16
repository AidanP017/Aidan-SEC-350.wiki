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
```

Lastly, a rule was added to the DMZ-to-WAN firewall to allow traffic from Log01 to the WAN network.

```
set firewall name DMZ-to-WAN rule 998 action 'accept'
set firewall name DMZ-to-WAN rule 998 description 'Allow Log01 (Jump) to WAN'
set firewall name DMZ-to-WAN source address '172.16.50.4'
commit
save
```
***
# Process 2: Additional Port Configuration
On Log01, 51820 was added as a port for accessibility on its firewall.

```
sudo firewall-cmd --add-port=51820/udp --permanent
sudo firewall-cmd --reload
```

The command ```sudo firewall-cmd --list-all``` was executed to verify that the port was added.

![image](https://github.com/user-attachments/assets/da7eb029-d394-4ccb-9e68-aa0bc823086f)
***
# Process 3: Wireguard Installation
With the firewall configurations made, I pulled the following script to Log01 by opening an SSH session on Traveler.

```
wget https://raw.githubusercontent.com/AidanP017/Aidan-SEC-350/refs/heads/main/SEC-350/log01/wireguard_install.bash
```

Then I ran the script to install Wireguard, generate the public and private keys, and handle other configurations: ```sudo bash wireguard_install.bash```

>[!Note]
To properly load the packages, you may have to run the script twice.

The following directory should now exist.

![image](https://github.com/user-attachments/assets/0bf98b5e-59e5-4087-832b-9e231ca2134f)

The **srvkey-private** and **srvkey-public** files include the generated private and public keys, the **client01** files include client and key information, and the **wg0.conf** includes information about the version of Wireguard installed and its configured connections.

>[!Note]
Make sure that the IP addresses and terminology (ex: PrivateKey, ListenPort) inside the **wg0.conf** file are correct before starting the Wireguard software.

![image](https://github.com/user-attachments/assets/375f291a-3067-46c2-8a99-0c67c99b0e4f)

To start Wireguard, run ```sudo wg-quick up wg0``` and verify its status by running ```sudo wg```.

![image](https://github.com/user-attachments/assets/cccbd46e-af23-49d4-a5d3-534d62aea44f)

Whenever it is desired to disable the software, you can run ```sudo wg-quick down wg0```.
***
# Process 4: Adding the Client
On Traveler, navigate to https://www.wireguard.com/install/ and download the Windows installer for Wireguard.

Using an SSH session from Traveler to Jump via port forwarding with Edge02's WAN IP, copy the contents of the **client01.conf** file and paste it in an empty tunnel added on Wireguard on Traveler. Then activate the connection and verify it by running the ping command on Wireguard's IP.

![image](https://github.com/user-attachments/assets/2c713e73-6261-464a-b3ee-713a3e23cfb0)
***
# Process 5: Testing the Connection
On Traveler, open a RDP session for the computer **10.10.10.1:3389**. This specifies the Wireguard IP with the RDP port.

![image](https://github.com/user-attachments/assets/2ffd689d-c4b0-46f7-9ad8-1bc69fcc0454)

If everything was performed successfully, it should prompt you to enter your credentials for MGMT02. You can proceed past the certificate warning.

![image](https://github.com/user-attachments/assets/ae0600ae-4d9f-48c2-ad24-2ec81dca72a4)

You should now be able to open up an RDP session involving Traveler --> Log01 --> MGMT02 using Wireguard.

![image](https://github.com/user-attachments/assets/7a3ed3cb-be4f-4d83-92b6-bcfdec1ac85b)