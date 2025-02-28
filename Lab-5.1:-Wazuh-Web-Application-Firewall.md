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
