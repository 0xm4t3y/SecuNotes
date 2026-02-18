
I discussed what is the difference between active and passive recon, which you want to check out first:
[[Passive Reconnaissance]]

I used there passive recon techniques, now we will do the opposite: be aware who you ping and traceroute! :p

![[Pasted image 20241122125129.png]]

# Web Browser

Practical, because it can be found on every system. You can open up develpoer tools, which has a lots of feature, I'd just skip that. But also here are some extensions for the browser:

- FoxyProxy
- User-Agent Switcher and Manager: you can pretend to be another OS os browser
- Weppalyzer

# Ping

The ping is like ping-pong (table tennis): you throw the ball, and expect it to get back.

If the server has enabled to recieve ICMP Echo packets, and both of you have a connection, it gives back an ICMP Echo Reply message. 

For a fix amount of tries, you can set the `-c` flag before the IP. The syntax would be

`ping -c 5 website.com`

This is equivalent to the `ping -n 5 IP/domain` on Windows systems

If the ping response is "Destination Host Unreachable", we can think of the following:
- The destination computer is still booting, turned off or has crashed (lol)
- It isn't connected to the network
- A firewall blocks ICMP packets (windows do it by default)
- You are not connected to the network

Basically just good to check your connection between you and the target


# Traceroute

It _traces_ the _route_ from your system to the target. 

The purpose of it is to **find IPv4 addresses** of the routers. It also displays the numbers of routers between the 2 system. Note that it can change as many routers use dynamic routing protocols.

The command would be simply 

`traceroute IP/domain`

On linux. and on windows, its shorted to `tracert IP/domain`

The room is also yapping about some TTLs, and how it counts the number of routers. It's kinda complex, I'll just leave it for later lol. Here is the link if you're interested:
https://tryhackme.com/r/room/activerecon


In practice, each line represents a hop on a router. The * symbol indicates that our system didn't receive two ICMP messages back.

![[Pasted image 20241122134017.png]]
This means we have 9 routers between us, and from the 3rd to the 5th, the server didn't respond directly to us.

# Telnet

The _Teletype Network_ protocol is a communicating protocol, that uses the **port 23** by default. It is pretty bad, because it's old, so doesn't use any encrypt mechanism, and sends all the data in cleartext, lol

It's secure alternative would be the **ssh**!

An example request would be:

`telnet IP PORT`

From telnet, to get a valid response, you have to set the `host:` value, and then hit enter twice (inconvenient, isn't it? 'cause it's old)

![[Pasted image 20241122140147.png]]

# NetCat

Netcat supports both TCP and UDP protocols, and it allows you to connect one machine to another via a listening port. Therefore it's a convenient solution for remote shells. 

It can also be used like telnet:

`nc IP PORT`


Here is a list of nc options:

| option | meaning                                                    |
| ------ | ---------------------------------------------------------- |
| -l     | Listen mode                                                |
| -p     | Specify the Port number                                    |
| -n     | Numeric only; no resolution of hostnames via DNS           |
| -v     | Verbose output (optional, yet useful to discover any bugs) |
| -vv    | Very Verbose (optional)                                    |
| -k     | Keep listening after client disconnects                    |
- the option `-n` will avoid DNS lookups and warnings.

