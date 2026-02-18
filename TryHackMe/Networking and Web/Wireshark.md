
# Parts to brake down 

Here is how different parts of it works
![[Pasted image 20241118095022.png]]

Here is a brake-down of what you see basically
![[Pasted image 20241118095252.png]]


- Wireshark uses **colors** to make your eyes easy to spot different protocols quickly: **View --> Coloring Rules...**
![[Pasted image 20241118095523.png]]


! You can also **merge** two files into one, under the **File --> Merge...** menu


Also useful to look at **Statistics --> Capture File Properties** for preperities of the file bazd meg


# Analyzing

There are **7** lines at a packet, which would represent the **7 OSI layers: **
![[Pasted image 20241118101050.png]]

- **Frame (layer 1, Psyhical):**  frame/packet and details specific to the Physical layer of the OSI model.
- **Ethernet (layer 2, Data Link):** source and destination MAC Addresses
- **Internet Protocol v4 (layer 3, Network):** source and destination IP addresses
- **... Protocol (layer 4, Transport):** details of the protocol was used, and source and destination ports
- **Reassembled Segments (Errors):** Segments from TCP that needed to be reassembled
- **HTTP (layer 5, Application):** details of the protocol was used
- **Line based data:** data from the protocol

- Packets are separated by a number
![[Pasted image 20241118103542.png]]
You can go instantly to a packet number by **"Go --> Go to Packet..."** or press **CTRL+G**


- You can also search for packets
![[Pasted image 20241118104320.png]]
By going **"Edit --> Find Packet"** 

- By **"Right Click --> Mark/Unmark Package(s)"** 
![[Pasted image 20241118104704.png]]


- Or instead of marking, you an also add **comments** to packages 
![[Pasted image 20241118104849.png]]
By **"Right Click --> Packet Comment..."**


- Also notable you can set the **Display format**
![[Pasted image 20241118105322.png]]
By **"Right Click --> Time Display Format"**



Expert info can provide a group of categories in three different severities. Details are shown in the table below.

|              |            |                                                          |
| ------------ | ---------- | -------------------------------------------------------- |
| **Severity** | **Colour** | **Info**                                                 |
| **Chat**     | **Blue**   | Information on usual workflow.                           |
| **Note**     | **Cyan**   | Notable events like application error codes.             |
| **Warn**     | **Yellow** | Warnings like unusual error codes or problem statements. |
| **Error**    | **Red**    | Problems like malformed packets.                         |
You can view them in **Analyze --> Expert Information**


#
- To **Export FIles** from the pcap file, you can go to **File --> Export Objects** and can basically set any filter
![[Pasted image 20241118135254.png]]
![[Pasted image 20241118135236.png]]


- By pressing **CRTL+G**, you can go immediately to a line by their packet number


- Also good to know how to **Apply thins as filters**. Of you got a specific packet you want to check, you can **right click --> Apply as Filter**. This will aoutofill the with a filter
![[Pasted image 20241118135853.png]]
![[Pasted image 20241118135831.png]]


- Also by using the **Conversation Filter from the right click menu**, you can filter to different packets, such as only TCPs, for example.
![[Pasted image 20241118140100.png]]
![[Pasted image 20241118140125.png]]

- You can also **colorize** different kind of protocols


- Or set a value to list them **as a column**
![[Pasted image 20241118140637.png]]
![[Pasted image 20241118140655.png]]


- Also notable that you can **Follow Streams**, which means you can follow the whole interaction
![[Pasted image 20241118140936.png]]
