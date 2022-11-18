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


Lab 4.1

In this lab I am familiarizing myself with Cisco Packet Tracer, and learning more about ARP and ethernet to gain an understanding about how they work together.

3.1) MAC Address of PC0 - 00D0-5826-8276-0030-F2B1-C10C

3.2) There is not an IP Address due to nothing being connected to the network yet.

3.3) IP addresses are also not assigned to the switch because it isn't hooked up to anything.

4.) There were no ARP entries found, because the computer is not hooked up to the internet.

5.) For the PCs to be on the same network means they have to be able to communicate with eachother.

Lab 4.2

Part 1:

A subnet mask is used to split an IP address into two pieces, one for the device itself and one for to identify what network it belongs to.

The default gateway allows for your network to communicate with outside networks, and is essentially how your home network communicates with the outside world.

Given that the MAC address is the hardware address for the switch, that is why they would be the same whether or not the packets are leaving or going to the switch.

How do you set the gateway address on a workstation in Packet Tracer?

To set the gateway address you choose the computer and enter it in global settings under config.

How do you set the IP and subnet mask on different interfaces of a multilayer switch?

You set the IP and subnet mask by choosing each ethernet device number within the config tab in the switch.

How do you enter simulation mode in Packet Tracer?

To enter simulation mode you hit the button in the bottom right named "simulation".

How do you set which types of packets you want to see in Simulation Mode?

To set what types of packets you want to see in simulation mode you have to hit edit filters and choose which types you'd like within the 3 categories, IPv4, IPV6, and Misc.

Lab 4.3

One tip I've learned is to make sure that the Router's ports are turned on, as this is something you need to do in order for it to function.

Simulation mode is used for capturing communication between the devices on the network, and in this case I used it to capture the Mac Addresses and source/destination IP addresses.

To save the configuration on the routers, you add the IP, subnet mask, and whatever else you need, and it will automatically save for you.



Lab 5.1

Deliverable 5: When replaced with the hub, I found that the ping actually went through, as opposed to before where the ping would stop at the router.

One thing I found useful during this lab was the use of cabling for the Sniffer, and it would only take the copper crossover cable between both the hub or switch and the sniffer. Otherwise, it took the normal ethernet cable from the sniffer to the router.
Connecting to the router was difficult due to troubleshooting the connectivity issue when trying to use the sniffer. 



**Lab 6-2**

Deliverable 3:

I found this lab to be quite honestly easier than many previous ones. Having a video to watch and refer was a great learning tool and resource for me to refer to while creating my network. I would love to have this kind of lab again, given the visual aid of seeing someone do the work is very helpful for me given I'm a visual learner.

One of the difficulties I had was with the serial port on the router, however, once I figured out I had set one of them to the wrong clock speed I immediately was able to fix the issue. Aside from this, I had no other struggles during this lab.



Lab 10-1 Notes:

Configuring RIPv2 is very easy, as it only includes selecting the RIP category in the configuration category, and afterwards going to the command prompt within packet tracer (CLI) and typing router rip, version 2, network (desired IP).

I fortunately didn't encounter any issues in this lab aside from getting on internet again with my work laptop to submit it!




Lab 11-1

Why can't PC's on different VLANs ping one another?
Answer: Given the computers are setup in a VLAN, they can only communicate with the given VLAN numbers that they were assigned, like PCs setup on the 10 network cannot communicate with the ones on the 20, and so forth. Given they are setup to talk to each other through the switches, they are setup as their own separate networks of computers, so only the desired computers can communicate with each other.

Journal Entries:
Creating a VLAN is very simple, you go to the configuration section in the switch, and add the desired name and VLAN number. After this, you add the given VLAN number to the desired ethernet port, so it knows which ports the specially assigned PCs will be talking on (This creates the Access port). Creating the Trunk port allows for the switches to link together and allow for the VLANs to mesh together, given they have the same VLAN number. In order to do this you choose Trunk instead of Access within the port setting for ethernet on the switch, and make sure you choose your desired VLAN numbers.



Lab 12-2


In order to configure the wireless router, you need to use the GUI, which is set up like an IRL router config.

In order to connect the routers and server, I needed to use crossover cables, otherwise the network wouldn't connect.

In order to connect to the Web Server, use http://192.168.30.15, as it directs you to the page that the server hosts!

Connecting to the wireless router results in dashed lines that represent a wireless signal.

One of the difficulties I had with this lab was redoing the router configuration after I forgot to save my profile within the router, so make sure to save your progress!








