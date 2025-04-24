# Purpose
In this lab, we installed Active Directory (AD) Domain Services on MGMT02, joined workstations to a created domain, installed Wazuh agents on MGMT02 and WKS01, and performed RDP tests from WKS01 to MGMT02.
***
# Installation of AD Domain Services
On MGMT02, install AD Domain Services on MGMT02. This can be achieved by opening **Server Manager** and navigating through the **Manage > Add Roles and Features** wizard. Once completed, make sure to promote the server as a domain controller.

![image](https://github.com/user-attachments/assets/5fbc6861-7447-4478-aa9f-146a76e4489b)

![image](https://github.com/user-attachments/assets/b30c9009-329f-4ecc-92b1-4490e83c2393)

![image](https://github.com/user-attachments/assets/6f3e46eb-2fc7-4086-ae53-d01d2ec1818e)
***
# Creation of AD Zones and Records
To create forward and reverse lookup zones as well as A and PTR records for hosts, I referenced the following section in [Lab 02 - DNS & ADDS Role](https://github.com/AidanP017/Aidan-SYS-255/wiki/Lab-02-%E2%80%90-DNS-&-ADDS-Role) from my SYS-255 tech journal.

* How to Add a DNS Record in Windows
***
# Additional FW-MGMT Configurations
## LAN-to-MGMT Firewall Rules 50 and 60
On FW-MGMT, I added rules 50 and 60 to the LAN-to-MGMT firewall to allow AD traffic to MGMT02 and allow the AD dynamic ports to join the domain, respectively.

```
configure
set firewall name LAN-to-MGMT rule 50 action 'accept'
set firewall name LAN-to-MGMT rule 50 description 'AD --> MGMT02'
set firewall name LAN-to-MGMT rule 50 destination address '172.16.200.11'
set firewall name LAN-to-MGMT rule 50 destination port '53,88,123,135,137,138,139,389,445,464,636,3268,3269'
set firewall name LAN-to-MGMT rule 50 source address '172.16.150.0/24'
set firewall name LAN-to-MGMT rule 50 protocol 'tcp_udp'

set firewall name LAN-to-MGMT rule 60 action 'accept'
set firewall name LAN-to-MGMT rule 60 description 'AD Dynamic Ports'
set firewall name LAN-to-MGMT rule 60 destination address '172.16.200.11'
set firewall name LAN-to-MGMT rule 60 destination port '49152-65535'
set firewall name LAN-to-MGMT rule 60 source address '172.16.150.0/24'
set firewall name LAN-to-MGMT rule 60 protocol 'tcp_udp'
commit
save
```

## MGMT-to-LAN Firewall Rule 30
I also added rule 30 to the MGMT-to-LAN firewall to allow MGMT02 to obtain web contents. This will be needed for installing the Wazuh agent on MGMT02 later on.

```
configure
set firewall name MGMT-to-LAN rule 30 action 'accept'
set firewall name MGMT-to-LAN rule 30 description 'MGMT02 --> Web'
set firewall name MGMT-to-LAN rule 30 source address '172.16.200.11'
set firewall name MGMT-to-LAN rule 30 destination port '80,443'
set firewall name MGMT-to-LAN rule 30 protocol 'tcp'
commit
save
```
***
# Adding WKS01 to the Domain
To add WKS01 to the domain, I referenced the following section in [Lab 02 - DNS & ADDS Role](https://github.com/AidanP017/Aidan-SYS-255/wiki/Lab-02-%E2%80%90-DNS-&-ADDS-Role) from my SYS-255 tech journal.

* How to Add the WKS01 Workstation to a New Domain

You will most likely need to manually change the DNS server to MGMT02's IP, but everything else can remain the same as provided by your DHCP server. If WKS01 is joined successfully, you should get this message.

![image](https://github.com/user-attachments/assets/462d8b0b-2122-4a8a-8d7f-9a9b14c7c3e4)

Restart WKS01 to apply the changes and verify them.

![image](https://github.com/user-attachments/assets/c3644c17-4dec-4c78-a82e-7ed3627a793b)

![image](https://github.com/user-attachments/assets/21c46187-800b-45d9-8036-6e24256ec460)
***
# Adding Wazuh Agents to MGMT02 and WKS01
To add Wazuh agents to MGMT02 and WKS01, I first created a new group called **windows** on the Wazuh dashboard.

**Management > Groups > Add new group**

![image](https://github.com/user-attachments/assets/2eeec76d-1a95-4f09-be22-7e8cd9cda00d)

From MGMT01, deploy a new agent with the following settings:

```
Package to download: Windows MSI 32/64 bits
Server Address: 172.16.200.10
Group: windows
```

As an administrative user on MGMT02 and WKS01, copy the provided command to install the Wazuh agents on these systems.

Then start the service on both VMs: ```NET START WazuhSvc```

The new agents should now be visible from the Wazuh dashboard.

![image](https://github.com/user-attachments/assets/6bfb65a0-981e-43b7-b7d8-1ddebac8524a)
***
# Opening a WKS01 --> RDP --> MGMT02 Session
To open an RDP session from WKS01 to MGMT02, I had to edit configurations on both workstations.

## WKS01
On WKS01, I created an inbound rule on the Windows Defender Firewall that allows port 3389.

![image](https://github.com/user-attachments/assets/5ca05cbb-7d66-4e00-bd97-2e98ac885420)

## MGMT02
On MGMT02, I added my named user to the "Remote Desktop Users" group to be used to faciliate the RDP connection from the **Active Directory Users and Computers** tab in Server Manager.

I navigated to **Active Directory Users and Computers > aidan.local > Computers** and entered the Properties settings for **WKS01-AIDAN**.

In the **Member Of** tab, I added WKS01 to the group "Remote Desktop Users" and applied the changes.

![image](https://github.com/user-attachments/assets/f2feca81-99dc-44f4-8413-e4a4a46239f3)

Then, in the Group Policy Management Editor, open **Local Security Policy** (type and run ```gpedit.msc``` in the Windows start search bar) and navigate to **Local Computer Policy > Computer Configuration > Windows Settings > Security Settings > Local Policies > User Rights Assignment**.

Here, look for the policy titled "Allow log on through Remote Desktop Services", enable it if not enabled, and edit the Properties settings to add the user **AIDAN\aidan** and the group "Remote Desktop Users" to the policy. Do not forget to apply the changes.

![image](https://github.com/user-attachments/assets/be4afeb2-1178-4d84-85d0-dfd4bfae21ba)

## Final Verification
Lastly, open up PowerShell on WKS01 and run ```Test-NetConnection -ComputerName 172.16.200.11 -Port 3389``` to verify that the RDP port is available. If everything is working properly, this command should output successfully.

![image](https://github.com/user-attachments/assets/06900e96-66d0-4b7f-884f-446221d9f8fb)

## Testing the Connection
On WKS01, open up the Remote Desktop Connection application and connect to MGMT02 at 172.16.200.11.

![image](https://github.com/user-attachments/assets/42496e9c-513d-4488-9ad1-a62186ccef95)

You should be prompted to enter your credentials for your named user on MGMT02. Ignore the warning and proceed with the connection.

If everything was done successfully, you should be able to open up the connection and verify it.

![image](https://github.com/user-attachments/assets/fa1c875c-889c-46b1-b11b-3133ec3f0760)
***
# Troubleshooting
While I was able to open a successful RDP session between WKS01 and MGMT02, I was initially rejected access and made two fixes to create the connection.

## Changes to the LAN-to-MGMT Firewall on FW-MGMT 
On FW-MGMT, I disabled rule 40 for the LAN-to-MGMT firewall as it contained a source address of 172.16.50.4 associated with Log01 (my Jump box). This was done to clear confusion when making the RDP connection.

```
configure
set firewall name LAN-to-MGMT rule 40 disable
```

After disabling rule 40, I created a new rule similar to this one but excluded the source address.

```
set firewall name LAN-to-MGMT rule 70 action 'accept'
set firewall name LAN-to-MGMT rule 70 protocol 'tcp'
set firewall name LAN-to-MGMT rule 70 destination port '3389'
set firewall name LAN-to-MGMT rule 70 destination address '172.16.200.11'
commit
save
```

## Definition for the "Access this computer from the network" Policy on MGMT02
THen on MGMT02, I had to reopen the Group Policy Management Editor and renavigate to **Local Computer Policy > Computer Configuration > Windows Settings > Security Settings > Local Policies > User Rights Assignment**.

Here, I looked for the policy titled "Access this computer from the network", enable it if not enabled, and edit the Properties settings to add the user **AIDAN\aidan** and the group "Remote Desktop Users" to the policy. Do not forget to apply the changes.

![image](https://github.com/user-attachments/assets/6d676a93-4708-4056-afc0-4e305cb303b3)

Once I finished with these troubleshooting steps, I was able to use RDP successfully.