# Purpose
The purposes of this documentation is to provide preparatory procedures for the class assessment in Week 11. The assessment will act as a progress bar for learning so far in the course and will evaluate student understanding of the material.
***
# FW01 Configuration Backup
Three virtual machines will be nuked prior to the assessment: RW01, Web01, and FW01. FW01 will require a lot of configurations, so it is vital to back up the previous configurations to GitHub.

Opening an SSH session for FW01 on MGMT01, enter the following command to obtain your current firewall configurations.

```show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"```

![image](https://github.com/user-attachments/assets/750b2edd-a53e-4953-af37-ef64986f9a4a)

From there, you can copy the contents to your GitHub code from MGMT01, which has network connectivity.

![image](https://github.com/user-attachments/assets/0a8c8038-fcf7-4573-a586-b539bee3c103)
***
# Edge02 Practice Configuration
For the assessment, Edge01 will take the place of FW01. For the purposes of practice, an Edge02 VM was provided.

To reference the appropriate steps to configuring the firewall for the assessment, I created the following entry:

* [[VYOS Manual and Automated Configuration]]

Continue to the next process after configuring the firewall (Edge02).
***
# Hostname Configurations
Edge02 should already have a configured hostname. Now configure the hostnames for Dhcp, Nginx, and Traveler.

## Dhcp and Nginx
For the Dhcp and Nginx VMs, use the following command.

Dhcp: ```hostnamectl set-hostname dhcp02-aidan```

Nginx: ```hostnamectl set-hostname nginx02-aidan```

## Traveler
For the Traveler VM, use the following command in PowerShell as an administrator.

```Rename-Computer -NewName "traveler2-aidan"```
***
# Sudo Users
Dhcp and Nginx should have named administrative users configured.

```
sudo adduser aidan
sudo adduser aidan sudo
```
***
# Installing Nginx
The Nginx web application should be installed on Nginx.

First, configure the network information for the VM via Netplan. Make sure the VM is also on the DMZ network using Web01's IP address (172.16.50.3).

```sudo vi /etc/netplan/00-installer-config.yaml```

Change these configurations.

* dhcp4: false
* addresses: 172.16.50.3/29
* nameservers: 172.16.50.2
* routes via: 172.16.50.2

![image](https://github.com/user-attachments/assets/9b818720-52ed-45ac-b6b5-09cf1cb9b8cd)

Then apply the changes: ```sudo netplan apply```

Test connectivity.

```
ping 8.8.8.8 (should work)
curl http://172.16.50.3 (should work)
```

Then update the packages and install Nginx.

```
sudo apt update
sudo apt install nginx
```

Browser navigation to your Nginx web server via MGMT01 and WKS01 should now be possible.

![image](https://github.com/user-attachments/assets/67c18bae-f42a-425c-819e-3ffcdd4af8e7)
***
# Configuring Nginx
Create an **index.html** file in the **/var/www/html** directory with the following contents:

![image](https://github.com/user-attachments/assets/eb89c997-97fa-4f92-a9f2-cb27fbb5ed5f)

Then restart Nginx: ```sudo service nginx restart```

Renavigate to your Nginx web page. It should now be updated with the custom page.

![image](https://github.com/user-attachments/assets/b2b0f117-fcb8-4653-85df-2ebe6576668c)
***
# Configuring Traveler
To configure the Traveler VM, reference the [WKS01 configuration](https://github.com/AidanP017/Aidan-SEC-350/wiki/Lab-3.1:-Segmentation#wks01-configuration) from Lab 3.1.

After doing so, Traveler should be able to browse to the Nginx web server at 172.16.50.3.

![image](https://github.com/user-attachments/assets/5635b373-4ac6-4f55-9832-61260fd42afe)

It should also be able to access the Nginx web server by browsing to Edge01's WAN interface (10.0.17.162).

![image](https://github.com/user-attachments/assets/5c656b13-ffae-4ee3-8f21-53cd057824c1)
***
# Configuring DHCP02
On DHCP02, configure the network information for the VM via Netplan. Make sure the VM is also on the LAN network and give it a unique, related IP address (ex: 172.16.150.11/24).

```sudo vi /etc/netplan/00-installer-config.yaml```

Change these configurations.

* dhcp4: false
* addresses: 172.16.150.11/24
* nameservers: 172.16.150.2
* routes via: 172.16.150.2

Then apply the changes: ```sudo netplan apply```

Test connectivity.

```
ping 8.8.8.8 (should work)
curl http://172.16.50.3 (should work)
```
***
# Wazuh Agents for DHCP02 and NGINX02
From MGMT01, deploy a new agent with the following settings.

```
Package to download: Linux DEB amd64
Server Address: 172.16.200.10
Group: linux
```

Copy the **wget** command to both DHCP02 and NGINX02 to install them as agents.

```
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.7.5-1_amd64.deb && sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' dpkg -i ./wazuh-agent_4.7.5-1_amd64.deb
```

Then reload and start the agents.

```
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
sudo systemctl status wazuh-agent
```

Both agents should now be visible from the Wazuh dashboard.

![image](https://github.com/user-attachments/assets/208fd95d-985d-44cd-bca5-1fe8c5fff980)
***
# Removing a Wazuh Agent
In the event that you run into configuration issues and need to completely remove the Wazuh agent from an Ubuntu system, use these commands.

```
sudo systemctl stop wazuh-agent
sudo dpkg --purge wazuh-agent
sudo rm -rf /var/ossec
sudo rm -f /etc/systemd/system/wazuh-agent.service
sudo systemctl disable wazuh-agent
sudo systemctl mask wazuh-agent
sudo rm -f /etc/systemd/system/wazuh-agent.service
sudo rm -f /lib/systemd/system/wazuh-agent.service
sudo systemctl daemon-reload
sudo dpkg --purge wazuh-agent
sudo apt autoremove --purge wazuh-agent
sudo find / -name "*wazuh*" (remove using rm command whatever shows up here)
systemctl list-unit-files | grep wazuh
dpkg -l | grep wazuh
```
***
# MGMT01 --> SSH --> NGINX02
To ensure that I could open an SSH session to NGINX02 from MGMT01, I had to remove the old key attached to the IP of 172.16.50.3, which used to be Web01 but no longer exists and now applies to NGINX02. Attempting to open an SSH session otherwise outputs the following message:

![image](https://github.com/user-attachments/assets/45e97fc3-8e2e-49de-89e5-bd086720bdbb)

To remove the old key for 172.16.50.3, I ran the following command:

```ssh-keygen -f "/home/aidan/.ssh/known_hosts" -R "172.16.50.3"```

After doing so, I was able to open an SSH session to NGINX02 and verify connectivity.

![image](https://github.com/user-attachments/assets/0f71b460-13be-4cb3-9968-eba5a24bc1a0)
***
# SSH Key-Based Authentication Between Traveler and Jump
Traveler should be able to perform SSH key-based authentication with Jump (Log01).

To set this up, generate the key pair in PowerShell on Traveler and give it a passphrase if desired (screenshots assume a passphrase was set up).

```ssh-keygen -t rsa -b 2048```

Then copy the contents of the public key.

```cat ~/.ssh/id_rsa.pub```

SSH into Jump (172.16.50.4) and paste the public key contents into the **authorized_keys** file.

```echo "your-public-key-content" >> ~/.ssh/authorized_keys```

Verify that the content has been pasted.

```cat ~/.ssh/authorized_keys```

Lastly, update the permissions for the directory and file.

```
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Now, reconnect to Jump from MGMT01 using the private key. It should succeed.

```ssh -i ~/.ssh/id_rsa aidan@172.16.50.4```

![image](https://github.com/user-attachments/assets/6b2daecd-948d-4df4-ac1c-2fdce9082f5a)
***
# SSH Key-Based Authentication Between WKS01 and DHCP02
For the purposes of the deliverable, I performed a similar process between WKS01 and DHCP02.

```
ssh-keygen -t rsa -b 2048
cat ~/.ssh/id_rsa.pub
ssh aidan@172.16.150.11 (DHCP02)
```

From here, I had to create **/.ssh/authorized_keys** on DHCP02 since this did not exist and change the permissions.

```
mkdir -p ~/.ssh
chmod 700 ~/.ssh
touch ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

Then I copied the public key contents to the file.

```echo "your-public-key-content" >> ~/.ssh/authorized_keys```

Now, reconnect to DHCP02 from WKS01 using the private key. It should succeed.

```ssh -i ~/.ssh/id_rsa aidan@172.16.150.11```

![image](https://github.com/user-attachments/assets/fc6409b1-66fa-4205-b66e-f376128ed201)
***
# Ubuntu DHCP Server
On DHCP02, I set up a DHCP server that would be used to serve a pool of IP addresses to the LAN network from .100 to .150. I would also verify that WKS01 could use DHCP addressing when configured.

First, I updated the repositories and installed the package.

```
sudo apt update
sudo apt install isc-dhcp-server
```

Next, I configured the server.

```sudo vi /etc/dhcp/dhcpd.conf```

I added the following content to the file.

```
subnet 172.16.150.0 netmask 255.255.255.0 {
  range 172.16.150.100 172.16.150.150;
  option routers 172.16.150.2;
  option domain-name-servers 172.16.150.2;
}
```

Then I specified the network interface for the LAN.

```sudo vi /etc/default/isc-dhcp-server```

```INTERFACESv4="ens160"``` <-- Points to alternate name of LAN interface on Edge02

Lastly, I restarted the server and verified its status.

```
sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server
```

![image](https://github.com/user-attachments/assets/f2ee5dee-9450-46a4-aa05-96fb31192689)

From there, I changed the network settings on WKS01 to automatically obtain an IP address and DNS information.

![image](https://github.com/user-attachments/assets/876b1026-9ba0-4d57-ad2c-d82092372264)

After doing so, DHCP addressing should work successfully. You should be able to browse the network and verify connectivity using the ```ipconfig /all``` command.

![image](https://github.com/user-attachments/assets/7572f9c5-9f98-4a27-aea8-5e267cd98e9d)

The same can be done for a Linux VM on the LAN network. In a terminal, open **nmtui** and switch the connection from **Manual** to **Automatic**. Then remove the existing IP information and reactivate the connection. You should now be able to browse the network and verify connectivity using the ```ip a``` command.

![image](https://github.com/user-attachments/assets/1e8765df-1188-430c-986b-6d3f47d2ceee)