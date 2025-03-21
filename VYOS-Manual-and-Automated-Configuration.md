# Step 1: Interface Configuration
Configure the WAN, DMZ, and LAN interfaces.

```
set interfaces ethernet eth0 address '10.0.17.162/24'
set interfaces ethernet eth0 description 'SEC350-WAN'
set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth1 description 'AIDAN-DMZ'
set interfaces ethernet eth2 address '172.16.150.2/24'
set interfaces ethernet eth2 description 'AIDAN-LAN'
```
***
#