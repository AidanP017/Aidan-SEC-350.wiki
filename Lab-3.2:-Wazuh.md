# Purpose
In this lab, we experimented with Wazuh, a more modern logging system, to monitor supported systems and install agents.
***
# Wazuh Installation on Jump
To start, Wazuh was installed on our Jump VM using the below commands.

```wget https://packages.wazuh.com/4.7/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i```

After the installation script completes, you will be given a username and password to log in to the web interface. You can access the webpage by navigating to the IP address for your Jump VM in a browser.

Your dashboard should look like this.

![image](https://github.com/user-attachments/assets/49cf8224-aa4d-40d2-8209-4b06d5b67c4c)
***
