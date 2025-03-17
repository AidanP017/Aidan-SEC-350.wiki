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
set nat destination rule 10 description 'HTTP --> Web01'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 destination port '80'
set nat destination rule 10 translation address '172.16.50.3'
set nat destination rule 10 translation port '80'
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
ssh-keygen -t rsa -C "jump-aidan"
cd /home/aidan/.ssh
ls
```

![image](https://github.com/user-attachments/assets/4ce1e11f-11f5-4fe5-a1ae-5ba26c421140)

Before copying the public key over to RW01, I verified that I could SSH into RW01 from Log01.

![image](https://github.com/user-attachments/assets/df358abc-279a-40a5-a478-09e92e6be2b3)

Then I copied the public key from RW01 to Log01 and saved it in the **/home** directory.

![image](https://github.com/user-attachments/assets/3aaf0525-2e0b-498e-b36f-c3095608a91b)

