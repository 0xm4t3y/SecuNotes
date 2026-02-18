![[clickjacking-infographic.svg]]
Clickjacking is an interface-based attack, when a user is tricked to clock an actionable content on a website.  

E.g, when a website says "You won", and you click to "accept it", you press an alternative hidden button, which can redirect you to somewhere else. 
The difference between **CSRF and clickjacking** is that it requires the user to perform an action. This is why it's called clickjacking!

Some protection against CSRF attacks are often provided by the use of a CSRF token:
the request is coming from an authentic website, so the CSRF token is valid from the user-side, which means it's useless against clickjacking attacks!



Burp has it's own tool for clickjacking called   _clickbandit_,   that works faster by creating a HTML file, containing a suitable overlay

# Check For the Vulnerability

To see if you can conduct an attack, check first, if you can use the site's address, in your own site, using the `<iframe>` header
![[Pasted image 20250423103001.png]]



# How To Construct A Basic Attack

Clickjacking relies on **CSS** to create and manipulate layers. The attacker also adds the target website as an **iframe** layer, to the decoy website. 
Here is an example code, how it's processed in the _style_ tag:

![[Pasted image 20241003001019.png]]

The opacity value here sets its opacity to a minimal, so that browsers won't be triggered to it. 

```HTML
<style> 
	iframe { 
		position:relative; 
		width: 1000px; 
		height: 700px; 
		opacity: 0.1;
		 z-index: 2; 
	} 
	div {
		position:absolute; 
		top: 515px; 
		left: 60px; 
		z-index: 1; 
	} 
</style> 
<div>Click me!</div> 
<iframe src="https://YOURID.web-security-academy.net/my-account"></iframe>
```
This is an example, of how it would look like. 

By modifying the opacity to a higher value, you can see more effectively where it is going to be placed. You want to place that button to the function's button you want to trigger.

# ClickBandit

Although you can manually create clickjacking PoC, that could be pretty time consuming and complex, so it's recommended to use burp's **clickbandit** tool for it. Just click on **Burp** at the top left corner, and select **Burp Clickbandit**

# Clickjacking Using Prefilled Input In URL

When we browse the parameters, we can see that there is an `email` parameter. We might be able to use it, to prefill their output. 
![[Pasted image 20241006141755.png]]

We can try to inject it to the URL, and observe weather it prefills the object or not:
![[Pasted image 20241006142038.png]]

using this email URL, we can put it to the **Clickjacking HTML script**, and it will also set the email value, using a simple URL parameter


**Conclusion:** adding the prefill into the url, and placing it into the iframe source, allows us to preset the configs we want to apply

# Frame Busting Scripts

Clickjacking attacks are possible **whenever websites can be framed!** This can be implemented via _JavaScript extensions_(NoScript). This scripts are often crafted to perform some or all of:

- checks and enforces that the current application window is the main, or on the top
- makes all frames visible
- prevent clicking on invisible frames
- intercept and flag potential clickjacking attacks to the user

This extension is built-in to the TOR-browser. see: https://noscript.net

## In the Other Hand

An effective worjaround is to use the **HTML5 iframe `sandbox`** attribute. When this is set with the `allow-forms` or `allow-scripts` values,
and the `allow-top-navigation` value is omitted, then the frame buster script can be neutralized as the **iframe** cannot check whether or not it is the top window:

`<iframe id="victim_website" src="https://victim-website.com" sandbox="allow-forms"></iframe>`

But `allow-top-navigation` is still, not available.


# How to Prevent CJ Attacks

Clickjacking is a browser-side behavior, so it depends upon the browser functionality. Server-side protection against it is provided by defining and communication over the use of components, such as iframes.  However, the implementation of protection depends upon, how the browser can use this mechanism. Two method for browsers are **X-Frame-Options** and **Content Security Policy**!

- **X-Frame-Options:** these can be:
1. `X-Frame-Options: deny` -  proibits the use of iframes or objects, using the deny directive
2. `X-Frame-Options: sameorigin`  -  framing also can be restricted to the _same origin_, as the website is using this directive
3. `X-Frame-Options: allow-from https://normal-site.com`  -  basically the same as above, but refers to a named website

X-Frame-Options is not implemented in every browser. But if it's used over **Content Security Privacy**, it can provide an efficient protection against Clickjacking!

- **Content Security Policy**
1. Or __CSP__, is a detection and prevention mechanism, that provides mitigation (light protection) against attacks like XSS and Clickjacking. It is usally implemented in the web-server as the return header, in a way of:
2. `Content-Security-Policy: policy`  -- CSP provides information about the permitted sources, so that they can't be implemented!
3. `Content-Security-Policy: frame-ancestors 'none';`  -  which basically equal to  _X-Frame-Options: deny_. 
4. `Content-Security-Policy: frame-ancestors 'self';`  -  which basically equal to _X-Frame-Options: sameorigin_.
5. `Content-Security-Policy: frame-ancestors normal-site.com;` 

**Conclusion:** To be effective against clickjacking and XSS, CPSs need careful development, implementation and testing, and should be used in multi-layers. 