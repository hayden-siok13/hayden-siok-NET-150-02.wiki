Objective: Our objective in this lab is to gain a better understanding of how to configure and troubleshoot RIP version 2. As well as reviewing basic router and switch configuration, enable RIPv2 on a router, advertise networks using RIPv2, and to observe and inspect RIPv2 packets

In this lab one of the trouble shooting steps that I had to take was to actually go into the routers CLI to enable RIPv2. I did not enable RIPv2 at first which meant that even though I had set up the RIP properly I wasn't able to ping.


Configuring RIPv2 on Cisco:
-First go into your router and navigate to the config tab
-From there select rip
-This now puts the router into RIP config, so now navigate to the CLI and type the command version 2
-Then you can navigate back to the config tab and back to RIP to enter the network addresses
-If you want to do all of it in the CLI, then enter the CLI and enter the command enable
-Followed by config, then use the command router rip to enter the config for RIP
-Now enter the command version 2, finally the networks can be entered using the the command "network X.X.X.X"