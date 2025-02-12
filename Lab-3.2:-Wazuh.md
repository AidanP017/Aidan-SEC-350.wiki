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
# Adding a Wazuh Agent on Web01
Next, we added a Wazuh agent on Web01 by first navigating to **Management > Administration > Groups** by clicking the arrow next to the **Modules** tab.

A new group called **linux** was added, which will contain the Web01 VM.

![image](https://github.com/user-attachments/assets/f0d62a4b-21b3-48a9-8d36-4b60cca05e22)

After this, navigate back to the **Agents** tab and deploy a new agent with the following information.

```
Package to download: Linux RPM amd64
Server Address: 172.16.200.10
Group: **linux**
```

From there, I used the provided command to install the agent on Web01. Then ran the following commands to start the agent and verify its status.

```
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
sudo systemctl status wazuh-agent
```

From there, I went back to the **Agents** tab to ensure that the agent was successfully added.

![image](https://github.com/user-attachments/assets/1ca55809-cc9f-4178-9863-2dcbd3cbdce3)
***
# Security Event Monitoring
Lastly, attempt to log in as an invalid user on Web01 until the connection is fully refused.

Then on the Wazuh dashboard, go to the **Agents** tab and click on your Web01 agent. From there, go to the **Security Events** tab and scroll down the page. You should see documents for security alerts on Web01 that you can expand, including the failed login attempt.

![image](https://github.com/user-attachments/assets/58da59e1-09b3-41d0-8714-2b264cc3fa75)