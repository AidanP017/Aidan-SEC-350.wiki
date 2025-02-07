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

