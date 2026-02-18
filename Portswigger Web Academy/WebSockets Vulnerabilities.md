
Websockets are often used, and they are inside the HTTP. They provide long-lived connections, with asynchronous communication, to both directions. It used for almost anything, including performing user actions, and to transmit sensitive info. 
![[Pasted image 20240807205216.png]]

Any vulnerability that arises with regular HTTP, can also arise with WebSockets. 

If that's not enabled by default, you should enable these inside the tools > proxy tab

![[Pasted image 20240808032732.png]]

You can manipulate the WebSockets, as well as it's handshake. 

# Manipulation

1. Capture a WebSocket message, and send it to the repeater
2. click on the pencil icon next to the websocket url
3. If you try to clone it or reconnect, the wizard will show details of the handshake request, which you can manipulate
4. When you then click "connect", the burp will try to use the configured handshake

# Vulnerabilities

- user-supplied input might be processed in unsafe ways, leading to a possible SQLi or XML external entity injection
- Some blind vulns might only be detectable using out-of-band (OAST) techniques. 
- If a manipulated data is transmitted via WebSockets to other users, it might lead to XSS or other client-side vulnerabilities. 

# Manipulating a Message to Exploit a Vulnerability

As a user send a message, it would look something like `{"message":"Hello Carlos"}`. 
A JSON token :D

It will be then rendered at the user's browser as `<td>Hello Carlos</td>`

Because it's directly injected to the code, it can lead us to an XSS. You want to perform `{"message":"<img src=1 onerror='alert(1)'>"}`

_**If you are able to see the traffic and the messages, it means these are stored in a database. That's why can it lead us even to an SQLi**._ If you regularly try to paste an XSS alert, it probably won't work, because as it's processed in the browser, it will be HTML encoded, not processed as a HTML **code**, and it will be used as a string, not as an image. 

# Manipulating a Handshake to Exploit a Vulnerability

Some vulns can only be found and exploited by manipulating the handshake. These misconfigurations includes:

- Trust in HTTP headers to perform security decisions, such as the `X-Forwarded-For` header.  
- Flaws _(mistakes)_ in session handling mechanisms, caused by the message process (determined (_meghatarozza_) by the handshake message)
- Attack surfaces by custom HTTP headers 

### Conclusion

You should look after suspicious HTTP headers