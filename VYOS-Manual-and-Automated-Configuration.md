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
# Step 2: Static Route Configuration
Configure the static route for network connectivity.

```set protocols static route 0.0.0.0/0 next-hop 10.0.17.2```

> Note: Do not use this default gateway address (10.0.17.2) for the assessment!
***
# Step 3: Nameserver Configuration
Configure the nameserver information.

```set system name-server '10.0.17.2'```

> Note: Do not use this default gateway address (10.0.17.2) for the assessment!
***
# 