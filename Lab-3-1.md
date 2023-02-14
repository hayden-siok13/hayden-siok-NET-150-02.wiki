Objectives: Our objectives in this lab is to work with ARP (Address Resolution Protocol) to learn how it is used between hosts on a LAN, recognize the basic flow of ARP, and find the role of broadcasts with ARP. In this lab we found the ARP broadcast the our computers used to find the default gateway's MAC address. We then found the ARP reply continuing further to look at the messages that were sent in the ARP request and the ARP reply. We looked at these pieces of data by creating a display filter for ARP traffic only. One thing that came up in this lab was while I was checking the arp on wireshark there was oddities coming up, called arp poisoning. 
Useful Terms/Commands:
-arp -d: clears the arp cache (if arp -d does not work try: netsh interface ip delete arpcache).
-arp -a: this is used to display the ARP table for a specific address.
-ip -s -s neigh flush all: This command is used to clear the arp cache of a linux system(newer versions).
-neigh flush all: used for the older version of linux.
