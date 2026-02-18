#web 

# Port Forwarding

This is an essential component when connecting to an app or services trough the net. Without this, it will only run on your own network, if you does not share the port. We have to do this change in a router!![[eb63570eb9f31d26ebd8207ec08058bc.svg]]

# Firewall

It permits and denies traffic, depends on the config. To be more specific, it checks: 
- Where the traffic is coming from? (has the firewall been told to accept/deny traffic from a specific network?)
- Where is the traffic going to? (has the firewall been told to accept/deny traffic destined for a specific network?)
- What port is the traffic for? (has the firewall been told to accept/deny traffic destined for port 80 only?)
- What protocol is the traffic using? (has the firewall been told to accept/deny traffic that is UDP, TCP or both?)

# LAN

## Router

The job of a router is to connect networks and pass data between them, this is called routing. It operates at layer 3 of the OSI model. It is useful when devices connected on many paths

![[a47c8c191d308906d91f680a5811e492.svg]]

## Switch

It is a dedicated networking, responsible for connection between the PC and the router. Usually it connects the PC via an ethernet cable. It operates at the layer 2 and 3 of the OSI model!. Layer 2 switches connects by MAC address, and it is responsible for sending frames to the correct device
![[Pasted image 20230921013937.png]]

Layer 3 switches sends frames just like layer 2 does, but it also send route packets to other devices using the IP protocol. It can separates kind of IP addresses with the technology called **VLAN** (**V**irtual **L**ocal **A**rea **N**etwork). It allows sepcific devices to be split up![[008ae2ff118eeb5680db5fa478fd925d.svg]]