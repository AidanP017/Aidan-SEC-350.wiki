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

To reference the appropriate steps to configuring the firewall for the assessment, I created the following entries:

* [[VYOS Configuration Part 1 - Hostname, Interfaces, and Network Information]] (Lab 1.1.1)
* [[VYOS Configuration Part 2 - NAT Rules]] (Lab 1.1.1, 2.2, 3.1, 4.1, 5.1, and 6.1)
* [[VYOS Configuration Part 3 - DNS Forwarding]] (Lab 1.1.1 and 2.2)
* [[VYOS Configuration Part 4 - Logging]] (Lab 2.2 and 3.1)
* [[VYOS Configuration Part 5 - Password Changes]] (Lab 2.2)
* [[VYOS Configuration Part 6 - RIP]] (Lab 3.1)
* [[VYOS Configuration Part 7 - Firewall Zones]] (Lab 4.1)
* [[VYOS Configuration Part 8 - SSH]] (Lab 6.1)
