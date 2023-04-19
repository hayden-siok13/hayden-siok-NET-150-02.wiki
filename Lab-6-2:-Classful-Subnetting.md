Objective: Our objective in this lab is to introduce how to add a new module to our router as well as using both serial links and RIP to allows routers to communicate their routes with one another. 

In this lab we had to set up three different networks consisting of two pcs and a switch. The switches were then each connected to a router. Two of the routers were then connected to one router. One area that I had a little trouble in was mixing up which serial was connected to each router in the one having both other router connected. This meant that when I tried to send any packets they died at the routers. Even though I had my RIP set up properly and with the correct version. 

How to Use RIP:
-When using RIP and subnetting RIP version two must be used
-To change RIP to version two one must enter the CLI and enter command enable
-Next command configure terminal
-Now the command router rip
-Finally the command version 2, which changes the RIP to version 2 on that router
-Now enter the desired Networks to be connected using the command network ###.###.###.###
-Must be done for each router
-Must use RIP version two when working with subnetting


