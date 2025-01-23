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