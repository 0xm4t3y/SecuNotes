#web 

# Information

Packets and Frames are small pieces of data. When forming a letter, we make a larger piece of information or message. A frame is at the layer 2, meaning there is no such information as IP addresses. Besides it, there is another package which contains data, it is called the frame. This process called **encapsulation**. When we talk about IP addresses, we talk about packets. When the encapsulating info is stripped away, we are talking about the frame. Packets basically small pieces of data. `The main difference between them is that packets does have IP adress information, meanwhile the frames does not.`
![[Pasted image 20230920205702.png]]

# TCP

TCP (or Transmission Control Protocol for short) is another one of these rules used in networking. The TCP/IP protocol consists of four layers:
- Application
- Transport
- Internet
- Network Interface

## The Three-way Handshake

It is called a three-way handshake because it sends the data - fuck it, here is how it works: 
![[Pasted image 20230921004046.png]]

here are some more of the main ones: 

![[Pasted image 20230921004137.png]]

When we connect to a server, we have to agree on a number, and a method of connection.

![[Pasted image 20230921004425.png]]



# UDP

The **U**ser **D**atagram **P**rotocol (**UDP**) is another protocol that is used to communicate data between devices. Because it is faster, and does not requires strong connection (not every packages goes trough, it makes it unstable but also faster, in case of a bad connection), so it makes udp to a stateless protocol. The three-way handshake does not occur here. The connection flows directly from the server, and vice-versa.
![[Pasted image 20230921010618.png]]



# Ports

Think of a ship. It has a harbour where it should dock. If the dock does not available, it cannot dock. This is same in cases of ports. Every connection has a port number between 65,535. For example, http:80, ftp:21 etc.