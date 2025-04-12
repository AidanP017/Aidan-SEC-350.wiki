# Purpose
In this lab, we enabled Remote Desktop Protocol (RDP) on MGMT02 as well as created DMZ to LAN and LAN to MGMT firewall rules to ensure connectivity for RDP to connect to MGMT02 by invoking an SSH connection from Traveler to Jump.
***
# Enabling RDP on MGMT02
First, make sure RDP is enabled on MGMT02. This will ensure that you can establish the desired connectivity.

On MGMT02, open **Server Manager** and go to the **Local Server** tab. Under the **Properties** tab for MGMT02, click on **Disabled** next to **Remote Desktop**.

In the **System Properties** tab that pops up, choose **Allow remote connections to this computer** and apply the changes. Then click **OK**.

![image](https://github.com/user-attachments/assets/e060b950-ba33-4a23-a44e-79ca2117bf62)
***
# 