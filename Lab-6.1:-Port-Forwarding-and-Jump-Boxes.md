# Purpose
In this lab, we implemented port forwarding to forward traffic to and from our DMZ network, as well as configured a "jump-box" to allow traffic into our network.
***
# Removing the Static Route from RW01
To start, remove the static route from RW01 that corresponds to the DMZ network. I used the below command.

```sudo ip route del 172.16.50.0/29 via 10.0.17.162 dev ens160```

![image](https://github.com/user-attachments/assets/ab6c5b12-df88-49cd-b4ff-d812b8adea4f)
***
# Port Forwarding
On FW01, I added an NAT destination rule to forward any traffic on port 80 coming to our firewall's WAN/eth0 interface to Web01.

```
configure
set nat destination rule 10 description "HTTP --> Web01"
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 destination port 80
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
commit
save
```

On RW01, **curl** the WAN/eth0 on FW01 and it should return the **index.html** contents of Web01.

![image](https://github.com/user-attachments/assets/d3e11ff4-e08a-4d5c-a351-80cbf2a26afd)
***
# The Jump Box
I modified Log01 to be my jump box as an initial access point for remote administration.

I changed the network adapter to DMZ before proceeding with the configurations.

Using **nmtui** and the command ```hostnamectl set-hostname [hostname]```, I changed the IP address to 172.16.50.4 and changed the hostname to **jump-aidan**. Remember to deactivate and reactivate the connection to refresh the changes.

If you were using Network Manager and Netplan to change the IP information, you can edit the **/etc/netplan/00-installer-config.yaml** file. There you can change the address to 172.16.50.4/29 and change the nameservers and **via** route to match the DMZ IP of FW01 (172.16.50.2). Then you can run the command ```sudo netplan apply``` to apply the changes.

![image](https://github.com/user-attachments/assets/afcda4bd-3807-41d8-bb61-7890ea6f0a07)

Afterward, I verified my new IP address and attempted to ```curl``` my web server.

![image](https://github.com/user-attachments/assets/d2854cd3-cefd-416c-97d6-c141bbf665bb)
***
# Firewalls and SSH
On FW01, I adjusted my firewall rules from LAN-TO-DMZ so MGMT01 can SSH into any server on the DMZ. FW01 should only listen for SSH on the LAN interface (172.16.150.2) and not on all interfaces (0.0.0.0/0).

```
configure
delete service ssh listen-address '0.0.0.0'
set service ssh listen-address 172.16.150.2
commit
save
```
***
# SSH Key Generation on RW01
On RW01, generate a key pair exclusively for SSH access to Jump with a passphrase.

```
ssh-keygen -t rsa -C "Aidan-SEC350"
cd /home/aidan/.ssh
ls
```

![image](https://github.com/user-attachments/assets/4ce1e11f-11f5-4fe5-a1ae-5ba26c421140)

Before copying the public key over to RW01, I verified that I could SSH into RW01 from Log01.

![image](https://github.com/user-attachments/assets/df358abc-279a-40a5-a478-09e92e6be2b3)

Then I copied the public key from RW01 to Log01 and saved it in the **/home** directory.

![image](https://github.com/user-attachments/assets/3aaf0525-2e0b-498e-b36f-c3095608a91b)
***
# Passwordless User Creation on Log01
On Log01, I created a passwordless user called **aidan-jump** and created a directory to store the public key.

```
sudo adduser aidan-jump
sudo mkdir /home/aidan-jump/.ssh
```

After doing so, I copied the public key to a file called **authorized_keys** in the directory I created.

```sudo cp /home/id_rsa.pub /home/aidan-jump/.ssh/authorized_keys```

Then I edited the permissions for the directory and file so I could make changes.

```
sudo chmod 700 /home/aidan-jump/.ssh
sudo chmod 600 /home/aidan-jump/.ssh/authorized_keys
```

In the **/etc/ssh/sshd_config** file, I uncommented the following line to enable public key authentication.

![image](https://github.com/user-attachments/assets/4715e19a-598b-4209-8e0e-5a0210c3c0f5)

Lastly, I restarted the SSH service: ```sudo systemctl restart sshd```
***
# Additional FW01 Configurations
## Port Forward Rule
On FW01, I created a port forward rule for TCP connections on port 22 (SSH) to Jump (Log01).

```
set firewall name WAN-to-DMZ rule 20 action accept
set firewall name WAN-to-DMZ rule 20 description "Port Forward Rule for TCP/22 to Jump"
set firewall name WAN-to-DMZ rule 20 protocol tcp
set firewall name WAN-to-DMZ rule 20 destination port 22
set firewall name WAN-to-DMZ rule 20 destination address 172.16.50.4
```

## SSH to Jump Rule
Then I created a rule that would allow SSH connections to Jump.

```
set nat destination rule 20 description "SSH from WAN to Jump"
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 destination port 22
set nat destination rule 20 translation address 172.16.50.4
commit
save
```

After adding these rules, I navigated to the **/home/aidan/.ssh** directory on RW01 and ran the following command to open an SSH session from Web01 to my FW01's eth0 address.

![image](https://github.com/user-attachments/assets/0cd1fc36-8063-464b-9053-2b7740280d9a)
***
# Creating an Account for the Internal Admin
By this point, I had a remote unprivileged passwordless user called **aidan-jump** and a privileged (sudo) user called **aidan**. I verified my work using the below commands. The asterisk in the output of the third command should indicate that no password entry exists in **/etc/shadow** for **aidan-jump**.

![image](https://github.com/user-attachments/assets/300a145f-2014-4821-9c74-23e02a9331da)
# Wazuh Agent Installation on Jump
Lastly, I installed the Wazuh agent on Jump. In order to do so, I used MGMT01 as root to obtain the Wazuh agent installation package for a Linux RPM amd64 system using the ```wget``` command.

```wget https://packages.wazuh.com/4.x/yum/wazuh-agent-4.7.5-1.x86_64.rpm```

Then I copied the package to Jump and placed it in the **~** directory.

```scp 'wazuh-agent-4.7.5-1.x86_64.rpm' aidan@172.16.50.4:~```

On Jump, I verified that the package was successfully copied over.

![image](https://github.com/user-attachments/assets/019e60d5-52e4-4e08-905a-7277b83a40f5)

Then I installed the package locally using the ```yum``` command. When running this command, Centos 7 will try several mirrors to install the package. Keep pressing **ctrl + C** to skip through the mirrors until the installation prompt is given.

```sudo yum localinstall wazuh-agent-4.7.5-1.x86_64.rpm```

Once the installation completes, edit the **/var/ossec/etc/ossec.conf** file to point to the Wazuh manager.

![image](https://github.com/user-attachments/assets/815d2360-4410-4de6-b68f-51ad44ed5b8c)

Then start the agent and verify its status.

```
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
sudo systemctl status wazuh-agent
```

![image](https://github.com/user-attachments/assets/7b7e93cf-10c0-4f8a-a73d-eb5f59d20810)

From there, you should now be able to see Jump in the **Agents** tab on the Wazuh dashboard.
***
# Changing the Group Associated With a Wazuh Agent
When the Wazuh agent is installed using the above method, the agent will be associated with the **default** group.

To associate the agent with the **linux** group to meet the lab's requirements, I went to my Wazuh VM and first ran the command ```sudo var/ossec/bin/agent_control -ls``` to identify the IDs for my Wazuh manager and agents.

![image](https://github.com/user-attachments/assets/1d1bffec-93bf-400f-be15-93b99ddc67d7)

Out of the list, **002** corresponds to Jump so this would be the agent to modify.

I removed the Jump agent from the **default** group.

```sudo /var/ossec/bin/agent_groups -r -i 002 -g default```

Then I added the Jump agent to the **linux** group.

```sudo /var/ossec/bin/agent_groups -a -i 002 -g linux```

Once done, I refreshed my Wazuh dashboard and was able to verify that Jump was not part of the **linux** group as desired.

![image](https://github.com/user-attachments/assets/fcde87c5-d1dd-47ab-81fe-7d2d3b396def)
# Issues and Troubleshooting
## Rsyslog Interference
One issue that I encountered was that I could not properly modify Log01 to be my Jump box. This affected my ability to capture a successful screenshot for the 4th deliverable. I fixed this issue by removing **rsyslog** from Log01, which still existed on the VM.

```sudo yum remove rsyslog -y```

## Firewall Confusion
Another issue I encountered had to do with my firewall rules. Despite having the necessary firewall rules in place, I attempted to configure other unnecessary firewall rules when I was having issues capturing a successful screenshot for the 4th deliverable. I decided to fix this issue by reverting FW01 to the state prior to starting the lab and reconfiguring the rules that I recorded here. This process fixed the issue and allowed me to capture a successful screenshot for the 4th deliverable.

## Log01 Connectivity Issues
The last issue that I encountered was with Log01 (Jump) and being able to **curl** the Wazuh agent installation package from outside the network. To work around this issue, I used the ```wget``` command in a modified way to download the package to MGMT01, copied it over to Log01 using the ```scp``` command, and installed the package locally using the ```yum``` command. This process allowed me to complete the installation and successfully configure the Wazuh agent on the VM.