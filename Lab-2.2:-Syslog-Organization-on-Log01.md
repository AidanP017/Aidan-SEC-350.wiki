# Purpose
In this lab, we used our MGMT01, FW01, Log01, Web01, and RW01 virtual machines to configure and test logs as well as their architecture.
***
# MGMT01 Setup
To start, update MGMT01 to be on your LAN network.

![image](https://github.com/user-attachments/assets/0068ab17-33f7-4298-8fa7-bb2b0a5609bb)

Power on the VM and configure the IP address and hostname using ```nmtui```.

Run the command ```ip a``` to verify your IP configurations.

Create a named user with the ```sudo adduser <username>``` command and configure sudo privileges with the ```sudo usermod -aG sudo <username>``` command.
***
# FW01 Configuration for MGMT01
## Source Rule
On FW01, create the source rule for MGMT01.

```
configure
set nat source rule 15 description "NAT FROM LAN to WAN"
set nat source rule 15 outbound-interface eth0
set nat source rule 15 source address 172.16.150.0/24
set nat source rule 15 translation address masquerade
commit
save
```

Run ```show nat source rule 15``` to display the rule.

![image](https://github.com/user-attachments/assets/1f92853a-e07f-4bcb-86a0-9574957d6d01)

## DNS Forwarding
Then, configure DNS forwarding for MGMT01.

```
configure
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
set service dns forwarding system
commit
save
```

Restart MGMT01 and you should now have network connectivity.
***
# Setting Up Google Remote Desktop for MGMT01
On MGMT01, set up Google Remote Desktop for accessing the VM.

Navigate to https://remotedesktop.google.com/headless and download the .deb file for Debian systems.

On another computer, navigate to the same page and proceed through the button prompts: Begin > Next > Authorize.

Back on MGMT01, open a terminal and navigate to the Downloads directory. Then enter the command provided to you on the other computer and set up a PIN.

![image](https://github.com/user-attachments/assets/e5729b43-2468-4320-8e1e-afa9ee93047b)

On https://remotedesktop.google.com/access, MGMT01 should show up in the list of remote devices. Log out of the VM.

![image](https://github.com/user-attachments/assets/4babdb6e-ee6b-4a2e-ab4f-cf3675fb799d)

On the other computer, access MGMT01 and enter the PIN you created. Choose the default XSession and enter your administrative password if asked.

From there, you should have remote access to MGMT01.

![image](https://github.com/user-attachments/assets/ac40c513-4471-4eef-b404-e4f4fa88ca8c)

Open a terminal and SSH into Log01. Make sure that your VM is on.

![image](https://github.com/user-attachments/assets/83e97f8a-3d4b-4e2b-acdd-4d24b633e3dc)
***
# Additional Log01 Configurations
## Log Organization
To segregate remote logs on Log01, they will be stored in a directory hierarchy.

Edit the **/etc/rsyslog.conf** file and reapply the comments like so.

![image](https://github.com/user-attachments/assets/2dc9b1ee-2cce-47d4-afbc-43ba8cc31d17)

Using the ```wget``` command, obtain the contents of the web page at https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf and do so in the **/etc/rsyslog.d** directory.

![image](https://github.com/user-attachments/assets/794f14cc-04a0-46a3-bba1-4a8ae320a595)

You can ```cat``` the configuration file to verify that it has been obtained.

![image](https://github.com/user-attachments/assets/e20afbf8-44a0-42e2-8f93-95908e00d4f3)

Restart rsyslog. Then SSH into Web01 and use the ```logger``` command to test logging.

![image](https://github.com/user-attachments/assets/7eec152f-a7db-4b4e-98c9-6888b629dd6d)

The screenshot below shows the log from Web01 and its contents.

![image](https://github.com/user-attachments/assets/b9654042-083a-4ab5-bdcf-1327886bf801)
***
# Additional Web01 Configurations
## Logging Authorization Events
On Web01, modify the rsyslog client configuration file created back in [Lab 1-1](https://github.com/AidanP017/Aidan-SEC-350/wiki/Lab-1.1:-Routing-and-DMZ#web01) to look like such.

![image](https://github.com/user-attachments/assets/ee8f0564-02d8-45a3-b58d-04d69e20696e)

Save the changes and restart rsyslog. This will allow you to log authpriv messages and have them be forwarded to the server.
***
# Testing Logs
On RW01, SSH into Web01 and generate at least 1 failed login attempt before logging in with the correct password.

Then on MGMT01, SSH into Log01 and ```cat``` the **sshd.log** file. You should see the failed login attempts from RW01 to Web01.

![image](https://github.com/user-attachments/assets/481619b3-252b-4b04-bb37-7ae6a95348ab)
***
# Additional FW01 Configurations
## Logging Authorization Events
Lastly, the VYOS configuration on FW01 was adjusted to send authentication messages to a remote Syslog server. In this case, it was Log01.

```
configure
set system syslog host 172.16.50.5 facility authpriv level info
commit
save
```

Exit out of the SSH session (if this was used from MGMT01) and attempt to SSH back into FW01 as a non-existent user.

![image](https://github.com/user-attachments/assets/2b362e22-83d6-4e9e-9507-210dfa5a922a)

Back on MGMT01, SSH into Log01 and run the ```tree``` command in the **/var/log/remote-syslog** directory.

In the event that the ```tree``` command is not installed, you will need to update the CentOS 7 repository to install updates with the ```yum``` command.

* Navigate to the **/etc/yum.repos.d** directory: ```cd /etc/yum.repos.d```
* Copy the configurations to the system: ```sudo wget "https://raw.githubusercontent.com/ItsMmmike/SEC-350/refs/heads/main/test/CentOS.repo"```
* Update the repository changes:
* * ```yum clean all```
* * ```yum makecache```
* Update Yum and install the desired package if needed.
* * ```yum update```
* * ```yum install tree```

The ```tree``` command in the screenshot below shows the tree structure of Log01's **/var/log/remote-syslog** directory, while the ```cat``` command shows the failed login messages from FW01.

![image](https://github.com/user-attachments/assets/6a0d5cae-b038-450e-a87e-b3772734361e)
***
# Other Important Configurations
## How to Change a VYOS Password
On FW01, you can change a VYOS password by entering the following commands.

```
configure
set system login user <username> authentication plaintext-password <new password>
commit
save
```

You should be able to enter your new password the next time you log in as your user.

## How to Set Up SSH Key-Based Authentication
On MGMT01, you can set up SSH key-based authentication by entering the following command: ```ssh-keygen``` (creating a passphrase is optional but recommended).

From there, you can copy the key pair to another virtual machine like Log01 or Web01.

```ssh-copy-id aidan@<IP Address of VM here>```

Then by opening an SSH session using the IP address of the virtual machine you copied the key pair to, ```ssh aidan@<IP address of VM here>```, you should be able to log in without a password.