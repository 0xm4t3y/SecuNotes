#web 

# Information 

The **OSI** model (or **O**pen **S**ystems **I**nterconnection Model) is an absolute fundamental model used in networking.  This critical model provides a framework dictating how all networked devices will send, receive and interpret data. One of the benefits of the OSI model is that devices can have different functions ans designs on the network while communication with other devices. At every layer the data travels trough, it filters it.

![[6d17472b87f8792dadde3bb06aa1fdaa.svg]]

# 7. Application

This layer determine  how the user should interact with the sent/received data.
A GUI which allows you to test your programs before

# 6. Presentation

Basically it works like a translator, from the layer 7. For example, when you send an email, the other user may have another email client to you, but the contents of the email will still need to display the same. Secu encryption (like HTTPS) occur at this layer.

# 5. Session

Once the layer 6 has done its job, the this layer create connection to the computer where the data is destined for. It synchronises the two computers to ensure they are on the same page before the data sent and received. It devides the data to small packets(small chunks of data), so if the connection is lost, it will not have to resend the the whole request, only the packet. 

# 4. Transport

It uses two protocols: **udp** and **tcp**. 

##### **T**ransmission **C**ontrol **P**rotocol (**TCP**)

This protocol is designed with reliability and guarantee in mind. not as fast as udp, but a lot more stable. It also makes error checking, which is pretty helpful
![[d47215ad75f503af0b06dacca9ebace6.svg]]

##### User Datagram Protocol (UDP)

It does not have the features like tcp has, in fact, it is pretty unstable. No error checking, no sunchronisation, no reliability. So basically, just let the net goes on, and if a packet is stuck, finger crossed that you will not get any packet loss. But, it is much faster than tcp, ![[3259184a7fd3dafed265974c31fc8c46.svg]]

# 3. Network


This is where the routing and the re-assembly of data comes in, from those packets, to the larger chunk. Firstly, routing selects which chunks of data should be sent. Wer are working with 3 ip adresses, 192.168.0.100, computer A and computer B. These protocols include **OSPF** (**O**pen **S**hortest **P**ath **F**irst) and **RIP** (**R**outing **I**nformation **P**rotocol). The factors that decide what route is taken is decided by the following:

- What path is the shortest? I.e. has the least amount of devices that the packet needs to travel across.
- What path is the most reliable? I.e. have packets been lost on that path before?
- Which path has the faster physical connection? I.e. is one path using a copper connection (slower) or a fibre (considerably faster)?

# 2. Data Link

Recives the packet from the 7th layer and adds in the physical **MAC** (Media Access Control) address of the receiving endpoint. Inside every network-enabled computer is a **N**etwork **I**nterface **C**ard (**NIC**) which comes with a unique MAC address to identify it.

# 1. Physical

It comploments of the hardware used in networking, it uses binary singals to transfer data.

![[Pasted image 20230924144034.png]]