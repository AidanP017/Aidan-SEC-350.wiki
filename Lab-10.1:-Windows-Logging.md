# Purpose
In this lab, we installed Active Directory (AD) Domain Services on MGMT02, joined workstations to a created domain, installed Wazuh agents on MGMT02 and WKS01, and performed RDP tests from WKS01 to MGMT02.
***
# Installation of AD Domain Services
On MGMT02, install AD Domain Services on MGMT02. This can be achieved by opening **Server Manager** and navigating through the **Manage > Add Roles and Features** wizard. Once completed, make sure to promote the server as a domain controller.

![image](https://github.com/user-attachments/assets/5fbc6861-7447-4478-aa9f-146a76e4489b)

![image](https://github.com/user-attachments/assets/b30c9009-329f-4ecc-92b1-4490e83c2393)

![image](https://github.com/user-attachments/assets/6f3e46eb-2fc7-4086-ae53-d01d2ec1818e)
***
# 

Navigate to **Control Panel > System and Security > System**.
Click **Change Settings**.
In the System Properties tab, select "Change"
Enter the domain name.
Add it. You should get a welcome message.

![image](https://github.com/user-attachments/assets/462d8b0b-2122-4a8a-8d7f-9a9b14c7c3e4)

Restart to apply changes.

![image](https://github.com/user-attachments/assets/351b1793-017a-4a8a-93b0-07d2ee6a642f)
