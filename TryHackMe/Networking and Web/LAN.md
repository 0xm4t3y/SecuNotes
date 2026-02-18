#web 
# Information

LAN stands for Local Area Network. First, we will start taking advantage of the topologies of the LAN, so basically the desing, or the look of the network of the LAN.

## Star Topology

The main theme is that the devices are individually connected via a central networking device, like a switch or a hub. Any info sent to a device - it was the central device. It is pretty expensive, in fact, if a switch gets damaged, the whole network is down! ![[Pasted image 20230925233718.png]]

### Bus Topology

It requires a single connection (backbone cable), and every computer connects to the cable. It is one of the most easier and efficient topology. The disadvantage of it is that it has a pretty small redundancy for failures. If the cable is broken, the connection is fucked up. Because it relies on one cable, that one is easily DOS-able. But at leas it is cheap
![[Pasted image 20230925234855.png]]

### Ring Topology

Or token topology is pretty similar, but computers are connected from each other from a loop, or a **ring**. It means that a device can only send data its received. If a device sends data to another, it will sends his data first to authenticate. Because the direction is simple, it is easy to debug, but it may have to visit many other devices before reaching the requested data. A broken cable still can brake the whole process. It is also a cheap solution. The data flows trough a ring, so if one loses the connection, all of them will!
![[Pasted image 20230925235840.png]]

## Switch

If a device uses an ethernet cable to connect, it goes to a port of the switch. It can be safe and comfortable for work or schools, because it can handle many computers and if one path goes down, another can be used. Switches can connect a large number of devices by having ports of 4, 8, 16, 24, 32, and 64 for devices to plug into. So it is more efficient, cause from the router, switches can send directly to the port of the device that wants the data. 

![[Pasted image 20230926000843.png]]


## Router

Its job is to connect between networks and pass data between them. It does this by **routing**. Routing is the process when data travelling across the networks, it creates a path in the network, so it is the more reliable for safe connections. ![[Pasted image 20230926001327.png]]


# Subnetting

It is the term given to splitting up network into smaller pieces. Like a cake, everyone wants a piece so everyone get the same quantity. Subnetting is you deciding who gets what slice. Take a business, you have 3 departments:
- Accounting
- Finance
- Human Resources

![[Pasted image 20230926133605.png]]


You need to know where are you sending information as much as network needs. Network makes difference between hosts and categorize them by using **IP addresses**. There are four of them, and they are divided by **.**-s and each selections are called octet. ![[Pasted image 20230926134441.png]]

It is represented as a number of four bytes (32 bits), ranging from 0 to 255. It has 3 subcategories: 

- **Network Address**:
Identifies the start of the network, it is usually 129.168.1.0

- **Host Addresses**
Identifies devices, can be anything from 0.2 to the limit of the users

- **Default Gateway**
Identifies the device that is responsible for sending data to another network

# ARP 

Stands for Address Resolution Protocol, and the MAC and IP addresses uses this kind of protocol.  It allows a device to associate its MAC addresses with an IP on the network. Each device keeps a log of the MAC associated with other devices. Each device stores its network data in cache. In case of ARP, its cache stores the identifiers of other devices on the network. 

In order to map IP and MAC addresses, the ARP sends 2 messages:
1. **ARP Resuest**
	 A message is sent to every other device on a network, to check if the IP marches with the MAC address
2. **ARP Reply**
	If a device have the requested UP, it returns an ARP reply. The device wil remember it and stores in its cache (**ARP entry**)
	
	![[Pasted image 20230926160838.png]]


# DHCP

Stands for Dynamic Host Configuration Protocol. It gives IP addresses automatically. When a device connects to the network, and it does not have an IP yet, it sends a request (**DHCP Discover**) to look after DHCP servers. Then the DHCP responses with an IP that is not in use, and offers it to the device 
(**DHCP Offer**). The device than sends a request, that it wants the IP 
(**DHCP Request**), which the server sends that if it has been completed, and the device can start using the IP address now (**DHCP ACK**)

![[Pasted image 20230926163305.png]]

