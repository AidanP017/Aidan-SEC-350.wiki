# rsyslog Configurations
## Log01
Allow UDP and TCP port 514 for syslog traffic permanently and reload the firewall.

```
sudo firewall-cmd --permanent --add-port=514/udp
sudo firewall-cmd --permanent --add-port=514/tcp
sudo firewall-cmd --reload
```

Run ```sudo firewall-cmd --list-all``` to ensure the ports were added.

Open the file **/etc/rsyslog.conf** with Vim and uncomment the following lines.

![image](https://github.com/user-attachments/assets/2db4f7fb-8d59-40ee-86ae-4a723a0f79c3)

Save your changes and restart the service: ```systemctl restart rsyslog```

Run the command ```netstat -tupan | grep 514``` to verify if **rsyslog** is listening to these ports appropriately.

![image](https://github.com/user-attachments/assets/449c3bb0-ac37-473d-8531-737aee1ee0be)
## Web01
Install **rsyslog** if not installed: ```sudo yum install rsyslog```

Run the command ```sudo vi /etc/rsyslog.d/sec350.conf``` to create a file called **sec350.conf** in the specified directory.

Make sure the following text is entered on the first line in the file.

![image](https://github.com/user-attachments/assets/f43a8aa2-8e7f-48fc-8dd8-5b25488c4589)

Save the file and make sure **rsyslog** is running.

```
systemctl start rsyslog
systemctl status rsyslog
```

On Web01, run the command ```logger -t test TESTFROMWEB01TOLOG01``` to send a message to Log01.

On Log01, run ```sudo tail /var/log/messages``` and the Web01 message should be visible.

![image](https://github.com/user-attachments/assets/e5a8564c-4458-41ac-8422-cab94c856efb)