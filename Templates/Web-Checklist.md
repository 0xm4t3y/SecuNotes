_A checklist to look after, when there is such an option at a web-application penetration test_


Built **FROM**: 
- Portswigger
- OWASP WSTG
- CTF strategy and experience


# Enumeration

- [ ] Enumerate and find every `endpoint` using `ffuff`, `gobuster` or `burp`
- [ ] Observe the SSL/TLS certificates using `shodan`, `crt.sh`
- [ ] Do an automatized vulnerability `scan` using  `burp scan++`, `nikto`, `nmap`, `OWASP-zap` or `Nessus`
- [ ] Discover its technologies, like `cms` and `frontend/backend` frameworks using `Wappalyzer`
- [ ] Check `source-code` after referenced URLs, and `JS functions`
- [ ] Check the `.git` directory
- [ ] Use the app as a normal user (walk trough everyting), and think like a developer!

**Conclusion**:

# Access Control

- [ ] Check `robots.txt` (if found denied ones, look up on this: [[Access Control]])
- [ ] Check every `request` for suspicious parameters in functions, using burp
- [ ] Check what request `headers` are blocked and allowed 
- [ ] `Decode` every encoded text you can

**Conclusion**:

# Authentication

- [ ] Check if you can `brute-force` usernames/passwords
	- [ ] If you get `IP-banned`, check out **[[Authentication Vulnerabilities]]**
	- [ ] If you get `account-locked`,  check out the same, lol
- [ ] Check if there is a `2FA`
	- [ ] Test if you can `skip the auth phase`, and go directly to the user page
	- [ ] If the code submitted as a HTTP-parameter, try to `brute-force` the code
	- [ ] If you get banned/locked-out, try out the same methods
- [ ] Check if you can set an email
	- [ ] If you can change other person's email
	- [ ] If you can do an `integer-overflow` [[Authentication Vulnerabilities#Integer overflow via e-mail registration (can be used for anything else)]]
	- [ ] If you can, use the organization's email-address, to see if it gives you more authentication permission
- [ ] Check if you can update user-details (update email, username etc.) and look how it's done
- [ ] If the authentication is done by a request, try to simply drop it


**Conclusion**:

# Clickjacking


- [ ] Check if the `<iframe>` header works
- [ ] Check if the site is using `CSRF` to validate inputs 
- [ ] Check the `x-frame-options` , and the `CSP` headers (know what is a great defense, so you can do the offense. Check [[Clickjacking#How to Prevent CJ Attacks]])
- [ ] Check if you can pre-fill data using the URL 

**Conclusion:**

# Cookies

- [ ] First, check if it's in an encoded format, and try to `decode it` (can cause authentication vulnerabilities)


# SQLi


- [ ] Check for `fields` that might communicate with a database, and try to inject characters (cookie fields, search fields, URL parameters etc.)
- [ ] Once identified the vulnerability, save the package from burp, and pass it to `SQLMap` ([[SQLi#What to Do First]])
- [ ] Identify the database n



# File Upload Function

- [ ] Check if the upload function is only relying on the content type, the name, or magic bytes
- [ ] Try each and every field, to see if you can bypass it
- [ ] If the page uploads it to a page, where it's only processed as an image (e.g), try path traversal (`../../file.png`)
- [ ] Try null bytes to exclude file extension (`shell.php%00.png`)
- [ ] Try injecting the php code, using steghide



# External HTTP interaction (SSRF, poisoning etc.)


- [ ] Check if the `referer` header allows you to send information to your own external server
- [ ] If it does, check if you can use the `X-Forwarded-Host` header is usable to poison via middleware (while requesting sm; a link or a token)


# XSS

- [ ] Try out simple PoC's and look at the source code. Then play with these:
- [ ] Select the insertion point using burp (if it founds it, that's the fastest)
- [ ] - If the `'` is escaped e.g; you should try to rather escape from the whole tag, and start a new one, by `</script><script>alert(1)</script>`
- [ ] If the `'` is escaped; you can try to use the char that it's escaped with, and try to use it yourself. `\'<script>alert(1)</script>`
- [ ] Write 2 scripts, and then the value `'<script>print()</script><script>again</script>somevalue`
- [ ] Encoding: URL or HTML encoding e.g
- [ ] Playing with the word: let's say the `<script>` word is banned. In this case, you can try to see if it only blocks it once, by `<scr<script>ipt>`, `<scscriptript>` or  `<scscscriptriptript>`
- [ ] Playing with the syntax: another example if the `<script>` tag is banned, you can try it with different cases, such as `<ScRipT>` or `<sCrIPt>`	
- [ ] Try with setting a new line, in case of a blacklist (`\r`, `\n`, `\t`) `javas\ncript:print()`
- [ ] If none of these worked, check out [[XSS#Bypass Techniques|Bypass Techs]]


# SSRF



# XML

- [ ] Try to perform logical mechanism and check for **sqli** (check out [[SQLi#Filter Bypass Via XML Encoding (HTML)|this writeup]])
- [ ] try with **XXE** attacks ([[XXE Injection|Check out this for more]])
 