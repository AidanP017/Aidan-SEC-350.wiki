# Purpose
In this lab, we set up and configured our Rw01, Fw01, Web01, and Log01 virtual machines.
***
# RW01 Configuration
To start, ensure that RW01 is on the WAN network.

![image](https://github.com/user-attachments/assets/af358c10-4e8f-4575-9704-9868390f33b8)

Log in and open a terminal. Then change the password using the ```passwd``` command to secure your default account.

Add a new user with your name using the ```sudo adduser``` command. Create a password and use the default values when prompted.

![image](https://github.com/user-attachments/assets/bd12f300-8e60-45ce-9669-034dbe88e234)

Use the below two commands to configure sudo privileges for the named user and configure the hostname.

![image](https://github.com/user-attachments/assets/3cfac67d-c699-4229-b666-21a67425eadb)

Using the ```nmtui``` command, configure the IP information for your VM.

Then run the ```ip a``` command to verify your IP configurations.

Lastly, verify connectivity by navigating to champlain.edu.

![image](https://github.com/user-attachments/assets/962e8dcd-4077-4300-9c67-2b5c0c6a0091)
***
# FW01 Configuration
To start, ensure that FW01 is on the WAN, DMZ, and LAN networks. Add a new network adapter if needed.

![image](https://github.com/user-attachments/assets/b7f6cbd7-e674-4496-863f-fc84fb99aee2)

Log in and set the hostname using the following commands. vyOS functions like a Cisco Packet Tracer terminal, so apply that knowledge to configure things properly.

**Important Note**: ```Ctrl + L``` to clear the terminal.

![image](https://github.com/user-attachments/assets/f9bf2910-1ccb-4746-ae64-6239aa0479d1)

Set the following descriptions for eth0, eth1, and eth2. Run the command ```show interfaces``` to verify their configuration.

![image](https://github.com/user-attachments/assets/875f955b-5117-4646-98da-578351514e96)

![image](https://github.com/user-attachments/assets/a5695946-db64-4836-ad01-0252ed06ac0b)

Using the command ```set interfaces ethernet ethX address IPADDRESS/MASK``` where ```X``` is between 0 and 2, configure the IP addresses and subnet masks to associate with each network adapter. Then commit the changes, save them, and exit.

Rerun the ```show interfaces``` command to verify the IP configurations.

For the default gateway and DNS, configure them referencing the below commands.

![image](https://github.com/user-attachments/assets/3a759ce1-542c-4104-a02f-7fd3ea906a7d)

Finally, ping google.com to verify proper connectivity.

![image](https://github.com/user-attachments/assets/33e8d236-372c-4632-9f1a-8fceee9781ac)
***
# Web01 Configuration
To start, ensure that Web01 is on the WAN network.

![image](https://github.com/user-attachments/assets/479423f0-bd2e-4b95-b001-719f6f00d5a2)

Run the ```nmtui``` command and configure the IP information and hostname. Reference [this](https://github.com/AidanP017/Aidan-SYS-255/wiki/Lab-03-%E2%80%90-Linux) for proper configuration steps.

Run the command ```ifconfig``` to verify your IP configurations.

Next, create a named user with sudo privileges.

```
useradd aidan
passwd aidan
usermod -aG wheel aidan
```

Then ping the default gateway/DNS to verify connectivity.
***
# Additional FW01 Configurations
## FW01 Configuration for NAT
To configure NAT on FW01, use the following block of code.

```
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
```

Display the rule by running the command ```show nat source rule 10```.

![image](https://github.com/user-attachments/assets/e9542bd1-324d-4598-8294-58de035ef17e)

On Web01, it should now be possible to ping by IP address but not hostname as of yet.

![image](https://github.com/user-attachments/assets/9f808724-1573-4dfc-80a1-245b62e9d488)

## FW01 Configuration for DNS Forwarding
To configure DNS forwarding on FW01, use the following block of code.

```
configure
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
commit
save
```

On Web01, it should now be possible to ping by hostname as well.

![image](https://github.com/user-attachments/assets/fedabbce-585f-4fbc-ac85-d0e60bacf613)
***
# Log01 Configuration
To start, ensure that Log01 is on the DMZ network.

![image](https://github.com/user-attachments/assets/159637d8-54cb-463b-8720-897dd9445a88)

Reference the steps for the [Web01 configuration](https://github.com/AidanP017/Aidan-SEC-350/wiki/Lab-1.1:-Routing-and-DMZ#web01-configuration) to complete the configuration for Log01.

When configured, verify connectivity.

![image](https://github.com/user-attachments/assets/9a222ff6-42c8-435b-8a44-6eda5bb98107)
***
# Additional Web01 Configurations
## Web01 Configuration for httpd
On Web01, install **httpd** by running the command ```sudo yum install httpd```.

Start **httpd** when installed and verify its status.

```
sudo systemctl start httpd
sudo systemctl status httpd
```
## Web01 Configuration for Firewall
Add ports 80 and 443 to the firewall on Web01.

```
sudo firewall-cmd --add-port=80/tcp --permanent
sudo firewall-cmd --add-port=443/tcp --permanent
```

Add **http** and **https** as services.

```
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
```

Then reload the firewall: ```sudo firewall-cmd --reload```

Verify that the ports were added: ```sudo firewall-cmd --list-all```
***
# Additional RW01 Configurations
## Testing httpd on Web01 From RW01
Next, RW01 was configured to tell it that any address in my DMZ should route via my firewall’s WAN interface. In this case, anything addressed to the 172.16.50.0/29 network will go through the 10.0.17.1XX router.

On RW01, go to the **Advanced Network Configuration** settings. Then open **Wired connection 1**.

Under the **IPv4 Settings** tab, click on **Routes**.

Then add the necessary route. In my case...

![image](https://github.com/user-attachments/assets/cfce473e-41a1-4794-a513-67d051bcfe37)

Click **OK** and save your configuration.

Run the command ```sudo systemctl restart NetworkManager.service``` to restart the network. Do the same on Web01 for consistency.

It should now be possible to navigate to my httpd server at **http://172.16.50.3** from RW01.

![image](https://github.com/user-attachments/assets/f47720a8-e0e2-4868-802f-26a5b8498861)
***
# rsyslog Configurations
## Log01
Allow UDP and TCP port 514 for syslog traffic permanently and reload the firewall.

```
sudo firewall-cmd --permanent --add-port=514/udp
sudo firewall-cmd --permanent --add-port=514/tcp
sudo firewall-cmd --reload
```

Run ```sudo firewall-cmd --list-all``` to ensure the ports were added.

Open the file **/etc/rsyslog.conf** with Vim and uncomment the following lines.

![image](https://github.com/user-attachments/assets/2db4f7fb-8d59-40ee-86ae-4a723a0f79c3)

Save your changes and restart the service: ```systemctl restart rsyslog```

Run the command ```netstat -tupan | grep 514``` to verify if **rsyslog** is listening to these ports appropriately.

![image](https://github.com/user-attachments/assets/449c3bb0-ac37-473d-8531-737aee1ee0be)
## Web01
Install **rsyslog** if not installed: ```sudo yum install rsyslog```

Run the command ```sudo vi /etc/rsyslog.d/sec350.conf``` to create a file called **sec350.conf** in the specified directory.

Make sure the following text is entered on the first line in the file.

![image](https://github.com/user-attachments/assets/f43a8aa2-8e7f-48fc-8dd8-5b25488c4589)

Save the file and make sure **rsyslog** is running.

```
systemctl start rsyslog
systemctl status rsyslog
```

On Web01, run the command ```logger -t test TESTFROMWEB01TOLOG01``` to send a message to Log01.

On Log01, run ```sudo tail /var/log/messages``` and the Web01 message should be visible.

![image](https://github.com/user-attachments/assets/e5a8564c-4458-41ac-8422-cab94c856efb)
***
# SSH Session on RW01
Finally, use an SSH session to log in to Web01 from RW01. Then in Web01, use another SSH session to log in to Log01.

![image](https://github.com/user-attachments/assets/ffe8585b-2385-40c5-8ef6-a1feef053ff5)