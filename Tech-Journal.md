Class Lab 1-1
9/2/22

Today in lab we utilized Kali Linux and Windows to learn about basic networking.


Part 1


IPv4 Address: 192.168.50.148
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.50.1


Physical Address: B0-6E-BF-61-3C-A0
DNS: 192.168.50.1

I pinged my File Server since I am at home with Covid, and it responded in 1ms as opposed to the 11ms time for Google.com. 

Part 2

There were 10 hops between me and Google, Firstlight.net was the name of many of the routers.

Bing.com has two IPs

www.champlain.edu has one IP





Lab 2-1

The purpose of this lab is to learn about Cisco Packet Tracer.

The copper straight-through cable type is the black cable with no dotted line.

The copper crossover cable is the dashed black line.

How do you deploy workstations and switches in Packet Tracer?
You place the computers by dragging them from the network devices and end devices.

How do connect these devices with cables?
You connect the devices via the cable section labeled "connections" and then connect the PCs to the switch via the black cable and use "fast ethernet". You then connect the switches using the copper crossover cable, which is the black dashed cable. You then select the gigabit option for connecting them.

How do you access the command-line terminal on a Packet Tracer PC?
You access the command line terminal by clicking on a PC, for instance, PC0, and choose "Desktop" and then "Command Prompt".


Lab 2-2
In this lab I observed LAN Activity by pinging the default gateway and pinging outside LAN IP's.

Default Gateway IP: 172.20.10.1

The Mac Address on my laptop is d0:53:49:10:60:11

The Mac Address on of the default gateway is 8a:a4:79:85:17:64

What is a MAC address and what are its components?
A Mac address is an address marked to every device on a network, made for hardware identification.

How to get a MAC address.
If you go to your console on windows, and type ipconfig /all, you will find the Mac Address listed there.

What is Wireshark and how to use it. 
Wireshark is meant for monitoring network usage, so you can use it to monitor network traffic by capturing packets.

How to find a protocol in Wireshark.
Once you have ran the packet capture, you will find a protocol by filtering for it via the display filter.


**Lab 3.1**

During this lab, we worked with Kali Linux to look at Address Resolution Protocol operations to see how layers 2 and 3 work together.

Part of this lab was done on my home network.

Default Gateway is 192.168.1.1

- Note - Use Sudo command in order to utilize administrative commands on personal machines.

Deliverable 1:
MAC address is 48:77:46:d6:d6:c2

Deliverable 2:
Arp Reply is found in Assignment upload.

Deliverable 3:
Message sent to the ARP Request was "Who has 192.168.1.1? Tell 192.168.1.105"
The Message received was "192.168.1.1 is at 48:77:46:d6:d6:c2"

I Pinged my file server since I am at home

Deliverable 4:
Had to use secondary computer to get screenshot of where the results would be

Delivery 5:
Submitted on Canvas via files.

Delivery 6:
I never got a reply from the google DNS server, all I did was keep sending the request for their IP.

To dump my Arp Cache, I used "Sudo arp -d" and then the IP of the default gateway that I was using.


**Lab 3.2**
During this lab we checked out broadcast domains on LAN!

Deliverable 1:
When I asked the system to ping 8.8.8.8, it asked who had 172.20.10.1

The source MAC address was d0:53:49:10:60:11
The MAC Address destination was 8a:79:85:17:64

I don't think that this MAC address is Google's, because Google has thousands of servers running, and giving out the MAC address of any of their machines could prove dangerous. I believe it is my own reflecting back at me, because the IP it asked about was 172.20.10.1, which is very similar to my own, which ends in a 2.


Unfortunately due to me being at home and my Kali laptop dying, I was unable to complete part II of the work, which I hope I can have the chance to make up Monday when I return if possible!














