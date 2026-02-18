# What is it?

Basically, when the server directly uses an inner program to reach something, like running a custom script. which would look somehow like `stockreport.pl`. 
In this case, you could simply insert a **&** symbol after it, and run other commands

!!! The following command separators works on both Windows and Linux:

- `&`
- `&&`
- `|`
- `||`

Unix-based only: 

- `;`
- New line (`0x0a` or `\n`)

The `whoami` command should work in windows and linux as well, so try with that command!

# Blind OS Injection

## Detecting it

Sometimes, you won't get back the result. In this case, you can verify the vulnerability by using the `ping -c 10 127.0.0.1` command e.g; to see the 10 second delay

At a request, check every field if that is vulnerable for it. try with typing a space, a **&** symbol, and then the ping command. Then set a command behind it. The email request for example, should look something like
![[Pasted image 20240906043601.png]]

## Exploiting it

If we know what directory are we currently in, we could try to write command outputs into files, and then open them. 
![[Pasted image 20240906044504.png]]

Then, we could simply open an image, and see how does the site opens an image, and use the same method to check our file

### Detecting with OAST Technique

Sometimes, even the ping or sleep command won't show anything back. In this case, we can send command outputs, into our server, using the **nslookup \`\whoami\`\.exploit.server command.**

! It is important to use the \`\ symbol. Then the result should look something like: ![[Pasted image 20240906050457.png]]

