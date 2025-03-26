# Manual Configurations
## Step 1: Set the Adapters
Set the adapters in the VM settings accordingly.

![image](https://github.com/user-attachments/assets/48bf3e62-6356-4797-89df-368c7e2cd74e)

## Step 2: Interface Configuration
Configure the WAN, DMZ, and LAN interfaces.

```
configure
set interfaces ethernet eth0 address '10.0.17.162/24'
set interfaces ethernet eth0 description 'SEC350-WAN'
set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth1 description 'AIDAN-DMZ'
set interfaces ethernet eth2 address '172.16.150.2/24'
set interfaces ethernet eth2 description 'AIDAN-LAN'
```

## Step 3: Static Route Configuration
Configure the static route for network connectivity.

```set protocols static route 0.0.0.0/0 next-hop 10.0.17.2```

> Note: Do not use this default gateway address (10.0.17.2) as the WAN interface for the assessment!

## Step 4: Nameserver Configuration
Configure the nameserver information.

```set system name-server '10.0.17.2'```

> Note: Do not use this default gateway address (10.0.17.2) as the WAN interface for the assessment!

## Step 5: NAT Rules Configuration
Configure the necessary NAT destination rules.

```
set nat destination rule 10 description 'HTTP --> Web01'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '172.16.50.3'
set nat destination rule 10 translation port '80'
set nat destination rule 20 description 'SSH from WAN to Jump'
set nat destination rule 20 destination port '22'
set nat destination rule 20 inbound-interface 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '172.16.50.4'
```

Configure the necessary NAT source rules.

```
set nat source rule 10 description 'NAT from DMZ to WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'
set nat source rule 15 description 'NAT FROM LAN to WAN'
set nat source rule 15 outbound-interface 'eth0'
set nat source rule 15 source address '172.16.150.0/24'
set nat source rule 15 translation address 'masquerade'
set nat source rule 30 description 'NAT FROM MGMT to WAN'
set nat source rule 30 outbound-interface 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'
```

## Step 6: RIP Configuration
Configure RIP routing for the LAN interface.

```
set protocols rip interface eth2
set protocols rip network '172.16.50.0/29'
```

## Step 7: DNS Forwarding Configuration
Configure DNS forwarding.

```
set service dns forwarding allow-from '172.16.50.0/29'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding allow-from '172.16.200.0/28'
set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding listen-address '172.16.150.2'
set service dns forwarding listen-address '172.16.150.3'
set service dns forwarding system
```

## Step 8: Firewall Zone Configuration
Create and configure the firewall zones.

```
set firewall name DMZ-to-LAN default-action 'drop'
set firewall name DMZ-to-LAN enable-default-log
set firewall name DMZ-to-LAN rule 1 action 'accept'
set firewall name DMZ-to-LAN rule 1 state established 'enable'
set firewall name DMZ-to-LAN rule 1 state related 'enable'
set firewall name DMZ-to-LAN rule 25 action 'accept'
set firewall name DMZ-to-LAN rule 25 description 'Wazuh agent communications with Wazuh server'
set firewall name DMZ-to-LAN rule 25 destination address '172.16.200.10'
set firewall name DMZ-to-LAN rule 25 destination port '1514,1515'
set firewall name DMZ-to-LAN rule 25 protocol 'tcp'
set firewall name DMZ-to-WAN default-action 'drop'
set firewall name DMZ-to-WAN enable-default-log
set firewall name DMZ-to-WAN rule 1 action 'accept'
set firewall name DMZ-to-WAN rule 1 state established 'enable'
set firewall name DMZ-to-WAN rule 999 action 'accept'
set firewall name DMZ-to-WAN rule 999 source address '172.16.50.3'
set firewall name LAN-to-DMZ default-action 'drop'
set firewall name LAN-to-DMZ enable-default-log
set firewall name LAN-to-DMZ rule 1 action 'accept'
set firewall name LAN-to-DMZ rule 1 state established 'enable'
set firewall name LAN-to-DMZ rule 10 action 'accept'
set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall name LAN-to-DMZ rule 10 destination port '80'
set firewall name LAN-to-DMZ rule 10 protocol 'tcp'
set firewall name LAN-to-DMZ rule 10 source address '172.16.150.0/24'
set firewall name LAN-to-DMZ rule 20 action 'accept'
set firewall name LAN-to-DMZ rule 20 destination address '172.16.50.0/29'
set firewall name LAN-to-DMZ rule 20 destination port '22'
set firewall name LAN-to-DMZ rule 20 protocol 'tcp'
set firewall name LAN-to-DMZ rule 20 source address '172.16.150.10'
set firewall name LAN-to-WAN default-action 'drop'
set firewall name LAN-to-WAN enable-default-log
set firewall name LAN-to-WAN rule 1 action 'accept'
set firewall name WAN-to-DMZ default-action 'drop'
set firewall name WAN-to-DMZ enable-default-log
set firewall name WAN-to-DMZ rule 1 action 'accept'
set firewall name WAN-to-DMZ rule 1 state established 'enable'
set firewall name WAN-to-DMZ rule 10 action 'accept'
set firewall name WAN-to-DMZ rule 10 description 'Allow HTTP from WAN to DMZ'
set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall name WAN-to-DMZ rule 10 destination port '80'
set firewall name WAN-to-DMZ rule 10 protocol 'tcp'
set firewall name WAN-to-DMZ rule 20 action 'accept'
set firewall name WAN-to-DMZ rule 20 description 'Port Forward Rule for TCP/22 to Jump'
set firewall name WAN-to-DMZ rule 20 destination address '172.16.50.4'
set firewall name WAN-to-DMZ rule 20 destination port '22'
set firewall name WAN-to-DMZ rule 20 protocol 'tcp'
set firewall name WAN-to-LAN default-action 'drop'
set firewall name WAN-to-LAN enable-default-log
set firewall name WAN-to-LAN rule 10 action 'accept'
set firewall name WAN-to-LAN rule 10 state established 'enable'
set firewall name WAN-to-LAN rule 10 state related 'enable'
```

## Step 9: Zone Policy Configuration
Configure the zone policies.

```
set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'
set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'
set zone-policy zone DMZ interface 'eth1'
set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'
set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'
set zone-policy zone LAN interface 'eth2'
set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'
set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'
set zone-policy zone WAN interface 'eth0'
commit
save
```
***
# Automated Configuration
## Step 1: Set the Adapters
Set the adapters in the VM settings accordingly.

![image](https://github.com/user-attachments/assets/48bf3e62-6356-4797-89df-368c7e2cd74e)

## Step 2: Note MAC Addresses
Note the MAC addresses of Edge02 for each adapter (WAN, DMZ, LAN). You may need to change these in the **config.boot** file before pulling it to the VM and automating the configurations.

![image](https://github.com/user-attachments/assets/49931e94-56cb-4044-b9ef-db9857e9064e)

## Step 3: Interface Configuration
Configure just the WAN and LAN interfaces.

```
configure
set interfaces ethernet eth0 address '10.0.17.162/24'
set interfaces ethernet eth0 description 'AIDAN-WAN'
set interfaces ethernet eth2 address '172.16.150.2/24'
set interfaces ethernet eth2 description 'AIDAN-LAN'
```

## Step 4: Static Route Configuration
Configure the static route for network connectivity.

```set protocols static route 0.0.0.0/0 next-hop 10.0.17.2```

> Note: Do not use this default gateway address (10.0.17.2) as the WAN interface for the assessment!

## Step 5: Nameserver Configuration
Configure the nameserver information.

```
set system name-server '10.0.17.2'
commit
save
```

> Note: Do not use this default gateway address (10.0.17.2) as the WAN interface for the assessment!

## Step 6 (optional): SSH Session
Open an SSH session on Edge02 from MGMT01.

```ssh vyos@10.0.17.162```

## Step 7: Obtain the **/config/config.boot** File
Obtain the **/config/config.boot** file that contains the rest of the configurations.

```
wget -O /config/config.boot "https://raw.githubusercontent.com/AidanP017/Aidan-SEC-350/refs/heads/main/SEC-350/edge02/config.boot"
```

## Step 8: Apply the configuration
Apply the configurations.

```
configure
load
commit
save
```

Browser navigation via MGMT01 and WKS01 should now be possible---as a way to test.