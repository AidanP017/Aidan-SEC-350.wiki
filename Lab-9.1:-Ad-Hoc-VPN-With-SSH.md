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
On Edge02, create a firewall rule that allows RDP traffic from the DMZ to LAN networks.

```
configure
set firewall name DMZ-to-LAN rule 10 action 'accept'
set firewall name DMZ-to-LAN rule 10 description 'RDP connectivity'
set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.11'
set firewall name DMZ-to-LAN rule 10 destination port '3389'
set firewall name DMZ-to-LAN rule 10 protocol 'tcp'
commit
save
```
***
# Additional FW-MGMT Configurations
## LAN to MGMT Firewall and NAT Rules
On FW-MGMT, create firewall and NAT rules that allows RDP traffic from the LAN to MGMT networks.

```
configure
set firewall name LAN-to-MGMT rule 40 action 'accept'
set firewall name LAN-to-MGMT rule 40 protocol 'tcp'
set firewall name LAN-to-MGMT rule 40 destination port '3389'
set firewall name LAN-to-MGMT rule 40 source address '172.16.50.4'
set firewall name LAN-to-MGMT rule 40 destination address '172.16.200.11'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 translation address '172.16.200.11'
set nat destination rule 10 translation port '3389'
set nat destination rule 10 destination port '3389'
set nat destination rule 10 protocol 'tcp'
commit
save
```
***
# RDP Connectivity Testing
On Traveler, open a command prompt or PowerShell prompt and enter the command ```ssh -N -L 3390:172.16.200.11:3389 aidan@10.0.17.162```. This command will invoke an SSH connection from Traveler to Jump that redirects RDP connections to MGMT02.

When prompted, enter the password for your named user on your Jump box (Log01). Then, open a remote desktop connection for **127.0.0.1:3389** by typing in **rdp** in the Windows search bar and selecting **Remote Desktop Connection Desktop App**. Click **Connect** after specifying **127.0.0.1:3389** as the computer.

![image](https://github.com/user-attachments/assets/e7ed0573-bc87-4dd7-9e52-062bddff1812)

If done correctly, the SSH connection from Traveler to Jump should redirect to MGMT02 and open a session.

![image](https://github.com/user-attachments/assets/7b728d1e-7a9e-484c-a20b-15a7a3f72e7c)
***
# Troubleshooting
## Adding Port Rules on MGMT02
On MGMT02, I added port rules for 3389 to ensure that the SSH command used for RDP connectivity testing would access 172.16.200.11:3389.

To do so, I went to the **Advanced Settings** tab for the **Windows Defender Firewall**. There, I added inbound and outbound firewall rules that allowed port 3389.

![image](https://github.com/user-attachments/assets/d0d0f9a5-2ae6-4472-b63c-c67940272d49)

![image](https://github.com/user-attachments/assets/54d9d818-78b0-40f3-acb6-1f7b9f59b87e)