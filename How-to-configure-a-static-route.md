To configure a static route:

* Click on the Router you wish the configure
* Click CLI at the top of the router window
* Type '_enable_' and hit Enter then '_config terminal_'
* Type the command '_ip route _' then insert the destination IP address followed by the subnet address of the IP and the IP of the network used to get there
* The final command should look like '_ip route 192.168.10.0 255.255.255.255 10.10.10.1_'