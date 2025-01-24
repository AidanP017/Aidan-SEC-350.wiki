# Purpose
For this lab, TBA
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