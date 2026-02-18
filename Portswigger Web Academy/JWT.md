![[Pasted image 20241027003819.jpg]]


**JSON Web Tokens** are basically the _format_ for sending JSON data between systems. Theoretically, it can send any kind of data, but is most used for authentication, session handling and access control mechanism. 

It has ti be stored **client-side within the JWT** itself, and this makes JWTs a popular choice, regardless of the fact that it makes convenient to interact with multiple back-end servers!

# Token Format

A JWT format consist of 3 parts: a **header,** a **payload,** and a **signature**. These are separated by a `.`

Here is a short example for the format: 

_eyJrCJhbGciOiJSUzI1NiJ9.**em9sZSI6ImJsb2dfYXV0aG9yIiwiZW1haWwiOiJjYXJsb3NAY2FybG9zLW1vbnRveWEubmV0IiwiaWF0IjoxNTE2MjM5MDIyfQ**.SYZBPIBg2CRjXAJ8vCER0LA_ENjII1JakvNQoPvy9ZdxEJbwTxRs_6Lb-fZTDpW6lKYNdMyjw45_alSCZ1fypsMWz_2mTpQ_

The header and payload generally **base64url-encoded**, which are basically just JSON objects. Then they being **hashed,** which creates the **signatre**. This process requires a _secret sign-in key_, and it is used to check the JWT wasn't modified!


Without knowing the server's secret sign-in key, it shouldn't be possible to generate the correct signature for the modified values

When decoding JWTs, your best friend will be https://jwt.io/

JWT has two subcategories:
- JWS (JSON Web Signature) and 
- JWE (JSON Web Encription)

When refering to JTW, it's primarly used for JWS

# Exploiting Them (Theory)

Mainly, the goal is to bypass authentication by modifying the token, which can lead you to **privilege escalation**.

JWTs are pretty customizable, and allows developers to decide many details, but this also leads to lots of security measures.  

# Practical Exploitation

_You probably want to use the `JSON Web Tokens` or the `JWT Editor` extension_

JWT's mechanism usually relies on 2 mechanism, according to a **Node.js** library (`jsonwebtoken`): a `verify()` and a `decode()` . In some rare cases, the verify process is simply passed by the developer.


Another, more relatable method, is to try to set the **algortihm method** to `none`!

This is called **unsecured JWT**, and if you do it (probably guessed it) the whole "authentication" method is dropped
![[Pasted image 20241027033706.png]]

Because you don't even use it, leaving the signature there can be confusing for the algorithm, so you have to delete it from there, leaving the `.` in there 
![[Pasted image 20241027034633.png]]


Another great way to try out, is the token basically tries to connect to the database, and validate the information from there. In that case, you can try to inject **SQL** commands, and try to get out of the simple request. Here is an example:
![[Pasted image 20241029012026.png]]


You can also increase the value of the **expiration date,** so you'll be able to inject further and further. In practice, it would look like the following:
![[Pasted image 20241029012328.png]]
You could change the value from `1618905304` to `1718905304`



This lab is not fully completed, you want to finish it in here: 
**https://portswigger.net/web-security/jwt !**