# Purpose
For this lab, we configured the **/etc/rsyslog.conf** file on RW01, Web01, and Log01 to yield outputs with time zone information and increased fidelity.
***
# RW01 Logging
On RW01, open a terminal.

If you type in ```date```, the date and time will display on the next line.

![image](https://github.com/user-attachments/assets/b9f77708-bd75-4289-b1ee-3bd78644db83)

By running the command ```logger -t test whattimeisit```, this will create an **rsyslog** entry. Then running the command below will allow you to filter the **rsyslog** for this entry using **grep**.

![image](https://github.com/user-attachments/assets/dc2b9fba-70af-4fb5-b275-50ba690c43eb)

However, the log entry does not know what the timezone or year are. This can be changed by editing the **/etc/rsyslog.conf** file.

Comment out the following line and restart **rsyslog**: ```sudo systemctl restart rsyslog```

![image](https://github.com/user-attachments/assets/503ddf4f-b0ad-46ab-9000-2570ff2788d5)

Now, by creating a new **rsyslog** entry, ```cat``` can be used like before to show increased fidelity and timezone information.

![image](https://github.com/user-attachments/assets/89c1f267-76f2-4a7a-80e6-5f7fcd01dbce)
***
# Applying Changes to Other VMs
## Web01
On Web01, open the **/etc/rsyslog.conf** and uncomment the following line.

![image](https://github.com/user-attachments/assets/fcf0ab76-8737-4ede-a074-eed9b11ba0bc)

Restart **rsyslog** and create a new log entry. Using the ```cat``` command in a similar manner, it should yield a similar output to that of RW01.

![image](https://github.com/user-attachments/assets/d3125c21-2a54-4e8f-ad71-4b223c1d7ff7)

## Log01
On Log01, repeat the same steps as [Web01](https://github.com/AidanP017/Aidan-SEC-350/wiki/Lab-2%E2%80%901:-Standardizing-on-Timezone#web01) as done on [RW01](https://github.com/AidanP017/Aidan-SEC-350/wiki/Lab-2%E2%80%901:-Standardizing-on-Timezone#rw01-logging).

When done correctly, once again using the ```cat``` command should yield a similar output to that of RW01 and Web01.

![image](https://github.com/user-attachments/assets/c3b8f494-25ea-4f4c-9c20-d6a2f8073e5d)