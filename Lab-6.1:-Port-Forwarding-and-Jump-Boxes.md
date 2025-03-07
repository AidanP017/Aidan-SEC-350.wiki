# Purpose
In this lab, we implemented port forwarding to forward traffic to and from our DMZ network, as well as configured a "jump-box" to allow traffic into our network.
***
# Removing the Static Route from RW01
To start, remove the static route from RW01 that corresponds to the DMZ network. I used the below command.

```sudo ip route del 172.16.50.0/29 via 10.0.17.162 dev ens160```

![image](https://github.com/user-attachments/assets/ab6c5b12-df88-49cd-b4ff-d812b8adea4f)
***
