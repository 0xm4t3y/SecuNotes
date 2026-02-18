
**S**erver-**S**ide **R**equest **F**orgery can provide you an opportunity, to make requests into their internal-only services, or external, causing a data leak. 

# Common Attacks

In case of SSRF, you would try to connect into the **server side**, which can be done by modifying the URL with the hostname, to e.g. `127.0.0.1` or `localhost`. 

## Example

Lets say an app needs to know if the product has in stock or not. To check it, it should look inside their own system. That's where SSRF takes advantage!

To check the product, the browser makes the following request: `stockApi=http://stock.weliketoshop.net:8080/product/stock/check%3FproductId%3D6%26storeId%3D1` 
Which we would try to use to reach the admin panel, inside the network: ``stockApi=http://localhost/admin``

$!$ if the administrative functionality relies on the trusted location, it can grant full access in lots of cases. It can happen because of:

- The access control check, might be **implemented in a different component**, that sits in front of the app
- It might be a recovery option to give **everyone admin access**, who can access it (funny right?)
- The admin interface might using a different port on their local network

![[Pasted image 20240827012238.png]]
_Only **that** request at **that** time can give you admin access_

## Against Other Back-End Systems

In some cases, the server can interact with back-end systems, which are banned from users. These systems often have non-routable private IP addresses. According to the information given above, You can often reach them without authentication, because they often have weak secu posture. 

These can be done if we know the IP. Let's say it's `192.168.0.68`. Then you would might access it, but in some cases, you have to guess it

First, enumerate the IP addresses, and look after the range that has the similar IP to `192.168.0.x` 
![[Pasted image 20240827015335.png]]

after you found it, request it's `/admin` site

# Avoiding Common Defenses

Or "Circumventing"

## Backlist-Based Input Filters

In some cases, apps are blocking sensitive URLs, and you will not be able to simply samba in, and type localhost to their requests. These might can be avoided by:
- using alternative **IP representation** of the local ip (`127.0.0.1`), such as: `2130706433`, `017700000001`, or `127.1`.
- register your own domain name that resolves `127.0.0.1`. E.g `spoofed.burpcollaborator.net` 
- obfuscate (hide) the blocked strings, using URL encoding, or case variation!?
- provide a URL that you control, which redirects to the target URL. (?) Try using different redirect codes and protocols for the target URL. e.g switching `http:` to `https:` URL **during the redirect** can bypass some SSRF filters

a great example can be 
 **stockApi=`http://127.1/%25%36%31dmin//delete?username=carlos`**, where the **a** letter is double URL encoded, and the local is **127.1**. 

## Whitelist-Based Input Filters

A whitelist looks after matches, so the filter may looks for it at the beginning, or contained with it. You may bypass this filter, by exploiting inconsistencies in **URL parsing**. 
Lots of features are overlooked in most cases, which can allow us SSRF using:
- Embed credentials in a URL before the hostname, **using `@`**. E.g - `https://expected-host:fakepassword@evil-host`
- The `#` character to indicate a URL fragment, - `https://evil-host#expected-host`
- Using a **DNS name** for it, e.g - `https://expected-host.evil-host`
- **URL-encode** like a drunk kid. Encode differently, so you might confuse the parsing code. encode random, and double
- **Combine** these!

## Via Open Redirection

It is also a bypass method, that you exploit an open redirection vulnerability. 
For example, the application contains an open redirection vuln: `/product/nextProduct?currentProductId=6&path=http://evil-user.net`

You can exploit SSRF and use this bypass via: `stockApi=http://weliketoshop.net/product/nextProduct?currentProductId=6&path=http://192.168.0.68/admin`

It's because the application first validates that the supplied `stockAPI` is an allowd domain, which it is.

As we are enumerating, we can see a redirecting page URL, which looks something like ![[Pasted image 20240827142100.png]]

As we check it, we can set other directions to our `path` variable, it will follow it. But what happens, if we try to reach an inner host via it? I mean we can try, and it will show us it's existed, but we won't be able to use them :c![[Pasted image 20240827142234.png]]

That's because, it's not communicating back to their server == we can't reach it either. The SSRF comes in, when the `stockApi` can allow us, to communicate with their inner system. but the syntax has to match, so we simply **copy the redirecting product URL**, and paste it to the `stockApi`. Of course, we want to set the path to our IP, and URL encode it, so the server can accept it. ![[Pasted image 20240827142930.png]]

This will now reach the admin interface!

# Blind SSRF Vulnerabilities

Basically, the back-end response is not returned back as front-end, so you can just _blindly_ do stuff. They **cannot** be trivially exploited to retrive sensitive data, but in some cases, you can reach RCE with it

## Finding an Exploiting Them

The most reliable way to detect them is using **out-of-band (OAST)** techniques. This includes you to set an HTTP request to one of our systems, and monitor for network interactions, which can lead us to RCE. It can scan inner IP ranges for us, and can make layers to find vulnerabilities.

The most effective way is **Burp Collaborator**. You can use it to generate unique domain names, send these in payloads to the app, and monitor their interactions. 

$!$ If a request is coming from the application to us, then it's vulnerable to SSRF.

![[Pasted image 20240827152119.png]]
You right click on the referer, and click `Insert Collaborator payload`. **You should put the http:// in front of it!** Then at the collaborator tab, click on `poll now`, and if it's vulnerable, you should see something like ![[Pasted image 20240827152346.png]]




#### Note
```text
It is common when testing for SSRF vulnerabilities to observe a DNS look-up for the supplied Collaborator domain, but no subsequent HTTP request. This typically happens because the application attempted to make an HTTP request to the domain, which caused the initial DNS lookup, but the actual HTTP request was blocked by network-level filtering. It is relatively common for infrastructure to allow outbound DNS traffic, since this is needed for so many purposes, but block HTTP connections to unexpected destinations.
```


# Finding Hidden Surface to Prevent SSRF


Sometimes, it is not that easy to find a referer. Sometimes it places only a a hostname or part of a URL to the request. 

Some applications uses data format _specifications_, that can allow the injection of URLs, that might get requested by the data parser for the format, (AKA a formatum adatkezeloje). This can be for example, the **XML** data format. If a site accepts XML datas, and can communicate from the client o the server, it might can be vulnerable to **XXE**, sometimes via SSRF.  