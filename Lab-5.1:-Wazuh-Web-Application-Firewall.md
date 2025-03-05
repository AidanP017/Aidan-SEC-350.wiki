# Purpose
In this lab, we augmented our Web01 VMs by adding a web application firewall (WAF) and tested its performance by running malicious HTTP requests against the Wazuh agent.
***
# Additional FW01 Configurations
On FW01, add a new rule to the WAN-to-DMZ firewall to allow established connections back through.

```
configure
set firewall name WAN-to-DMZ rule 1 action 'accept'
set firewall name WAN-to-DMZ rule 1 state established 'enable'
```

Then, add a new rule to the DMZ-to-WAN firewall for dealing with software updates.

```
set firewall name DMZ-to-WAN rule 999 action 'accept'
set firewall name DMZ-to-WAN rule 999 source address '172.16.50.3'
commit
save
```
***
# Mod Security Installation
On Web01, install Mod Security.

```
sudo yum install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y
```

When the installation completes, remove rule 999 created on FW01.

```
configure
set firewall name DMZ-to-WAN rule 999 disable
commit
save
```

Restart Apache: ```systemctl restart httpd```

Then run the following commands to verify that Mod Security was loaded.

![image](https://github.com/user-attachments/assets/16d1d7a5-af9c-41e6-856d-5a24a467e4f7)

![image](https://github.com/user-attachments/assets/ea9dad24-008f-4352-8cc4-b74cfa9d51f3)
***
# Testing Mod Security
On RW01, use the ```curl``` command to access Web01 by its IP address.

![image](https://github.com/user-attachments/assets/4f74ec5e-dd9b-4b19-b8c2-84c8ad17a575)

On Web01, I created the following .php file in the **/var/www/html** directory.

![image](https://github.com/user-attachments/assets/68d96b75-7171-4b68-87b5-8f58692e83a3)

Then I changed the extension of the **index.html** file to **index.htm**, removed the **/etc/httpd/conf.d/welcome.conf** file of the default Apache webpage, and restarted Apache.

On RW01, I ran the command ```/sbin/ifconfig``` on the **shell.php** file to execute remote code.

![image](https://github.com/user-attachments/assets/7f08da07-d4df-44de-9ad6-775d935adbb2)

On the other hand, running the command ```cat /etc/passwd``` in the web shell denied access. 

![image](https://github.com/user-attachments/assets/eef21a81-949a-49a4-bf3c-0e96336f6632)

Apache should pick up on the error and log it.

![image](https://github.com/user-attachments/assets/2b5446f5-490b-430e-a993-d3c945759b5a)

Wazuh should also pick up on the error and log it.

![image](https://github.com/user-attachments/assets/0c2ac39d-87d4-4b55-9656-f55235d03ab2)
***
# Troubleshooting
## Unable to install **curl** on RW01
I was unable to use the ```curl``` command to access Web01 from RW01. This issue was because I did not have **curl** installed, but I was also not able to update my packages since my repository keys were expired. To fix this error, I ran the following command.

```
sudo wget -qO - https://dl.google.com/linux/linux_signing_key.pub | sudo tee /etc/apt/trusted.gpg.d/google.asc >/dev/null
```

Then I ran ```sudo apt update``` and ```sudo apt-get install curl```. I was now able to update the packages and install **curl**.

## Unable to obtain web contents on Web01
I was also unable to obtain web contents on Web01. This issue was because disabling rule 999 on FW01 blocked out outside traffic to Web01. In order to fix this issue, I re-enabled rule 999 on FW01 using the following commands.

```
configure
delete firewall name DMZ-to-WAN rule 999 disable
commit
save
```

Re-enabling this rule allowed me to ping google.com and access outside of the network on Web01.