
![[xxe-injection.svg]]
**XML external entity injection**: allows you to manipulate a web application's processing of XML data. It can allow to view files and to interact with the back-end system (yes, it can lead to [[SSRF]] attacks)

# Their Appearance

Some web applications use the XML format, to transmit data between the browser ad the server. For that, they use a standard library, or platform API! As most vulnerabilities, it's mainly caused because of misconfigurations, and dangerous features. 

# XML Entities

To understand XXE, you should also know what XML is. XML (**extensible markup language**) is designed to **store and transport data!** 

It is a way of representing an item of data, instead of simply using the data (don't ask yet). In XML, specific characters are **illegal**, so every strange syntax needs to be html encoded. 
E.g `<` is represented by `&lt;`.

## What DTDs are?

DTD stands for **Document Type Definition**. It contains "explanations" that defines the structure of an XML document. It is used by the `DOCTYPE` element, at the start of the document.

There are also **XML custom entities**, that can be defined like the following syntax:

`<!DOCTYPE foo [ <!ENTITY m4t3y "becoming 1337" > ]>`
This definition means that any references to the entity `m4t3y` will be replaced with the `"becoming 1337"` 


Also unmissable to mention **XML external entities**, which are the built in declarations of some entities:

`<!DOCTYPE foo [ <!ENTITY ext SYSTEM "http://normal-website.com" > ]>`
This uses the `SYSTEM` entity, which communicates with their. It also can be used with the `file://` protocol, which can allow you read system files (in case the site is vulnerable :p)
`<!DOCTYPE foo [ <!ENTITY ext SYSTEM "file:///etc/passwd" > ]>`

# Exploiting XXE

There are 4 ways to Exploit XXE to:

- **Retrieve system files**
- **Perform SSRF attacks**
- **Exfiltrate data out-of-band**
- **Retrieve data via error messages**

## Retrive Files Using XXE

When we send a request, we can observe that it uses XML to process our requests.

If we want to read a file, we first have to declaire an entity, and then we have to set a reference to it.

For declaring, we can use the following PoC:
`<!DOCTYPE foo [ <!ENTITY m4t3y SYSTEM "file:///etc/passwd"> ]>`

As we declaired the entity in the name of `m4t3y`, the correct way to refer to it is `&m4t3y;`

The key here, is to guess what part of the request is being sent back to us. If I'd put the entity refer to the `storeId` field, it may would run, but wouldn't gave back us anything 
![[Pasted image 20241026233035.png]]


Note that **in real life**, the number of data values would be much bigger. In that case, you might have to try to inject the reference into every each one, to see what gives back the output

## Perform SSRF Using XXE

To make it happen, you have to define an entity using the URL you want to get access their back-end system. 

![[Pasted image 20241027002723.png]]
By trying with a basic request to it's mainframe server, it gives us back the API it also has:
![[Pasted image 20241027002643.png]]

We want to try to inject the API value `latest` to our request URL. The request would then look like
`<!DOCTYPE foo [ <!ENTITY m4t3y SYSTEM "http://169.254.169.254/latest/"> ]>`


Also I don't have to say, it probably won't just have 1 internal API, so you should keep continuously "enumerate" and observe, until you got everything!




This topic is not yet fully completed, you want to continue it at: 

**https://portswigger.net/web-security/xxe !**