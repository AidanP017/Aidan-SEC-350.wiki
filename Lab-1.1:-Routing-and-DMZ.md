# Purpose
In this lab, we set up and configured our Rw01, Fw01, Web01, and Log01 virtual machines.
***
# RW01 Configuration
To start, ensure that RW01 is on the WAN network.

![image](https://github.com/user-attachments/assets/af358c10-4e8f-4575-9704-9868390f33b8)

Log in as Champuser (Ch@mpl@1n!22) and open a terminal. Then change the password using the ```passwd``` command to secure your default account.

Add a new user with your name using the ```sudo adduser``` command. Create a password and use the default values when prompted.

![image](https://github.com/user-attachments/assets/bd12f300-8e60-45ce-9669-034dbe88e234)

Use the below two commands to configure sudo privileges for the named user and configure the hostname.

![image](https://github.com/user-attachments/assets/3cfac67d-c699-4229-b666-21a67425eadb)

Using the ```nmtui``` command, configure the IP information for your VM.

Then run the ```ip a``` command to verify your IP configurations.

Lastly, verify connectivity by navigating to champlain.edu.

![image](https://github.com/user-attachments/assets/962e8dcd-4077-4300-9c67-2b5c0c6a0091)
***

