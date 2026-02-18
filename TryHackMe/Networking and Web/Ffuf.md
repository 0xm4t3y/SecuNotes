#web 

# Information

Stands for Fuzz Faster U Fool, and it is a pretty fast and useful tool for web enumeration, fuzzing and directory brute forcing. RTFM!

# Basics

RTFM you mf bitch

Example (which worked, meg ko becsulni):
`ffuf -w /usr/share/seclists/Discovery/Web-Content/big.txt -u http/s://<URL>/FUZZ -mc all -fs 42 -c -v -r -mc 200`

There are 3 default requirements to set: `-u`, `-w` and to set the 'FUZZ', or the keyword which we try to implement. For more information, RTFM. E.g: `ffuf -u http://<ip or dn>/FUZZ -w /usr/share/seclists/Discovery/Web-Content/big.txt`. You can use other keywords instead of fuzz, `NORAJ` for example, whatever it would mean. 

We can also set a flag by default, the `=ic` e.g. With this flag, ffuf will ignore comments, headers and everything that a normal wordlist should not contain

You are not only able to fuzz the default selection, you are able to fuzz **everywhere** on the site. By that, you can **find extensions** as well, for example, you can fuzz on the index page, via the file ``Discovery/Web-Content/raft-medium-files-lowercase.txt``
``` text
.asp   
.aspx   
.bat   
.c   
.cfm   
.cgi   
.css   
.com  
.dll
.exe
```
which is under the seclists. E.g. `ffuf -u http://10.10.40.16/indexFUZZ -w /usr/share/seclists/Discovery/Web-Content/web-extensions.txt`. 

With that information of what extensions does the site use, we are able to use that to set them as extensions after the links. `ffuf -u <url>/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-words-lovercase.txt -e .php,.phps`. We can set a hide option for specific status codes, with the `-fc` flag as well, or set the status code you want to see via `-mc 200`. You can set also regex lines to filter with the flag `-fr '/\..*'`  

Ffuf also allows you to fuzz API endpoints, and if you want to know which parameters are accepted, you fuzz! You simply add the parameters as behind the required directory, and beyond the =1. For example: `ffuf -u 'http://MACHINE_IP/sqli-labs/Less-1/?FUZZ=1' -c -w /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt -fw 39`.
`﻿$ ffuf -u http://MACHINE_IP/sqli-labs/Less-11/ -c -w /usr/share/seclists/Passwords/Leaked-Databases/hak5.txt -X POST -d 'uname=Dummy&passwd=FUZZ&submit=Submit' -fs 1435 -H 'Content-Type: application/x-www-form-urlencoded'`  Here we have to use the POST method (specified with `-X`) and to give the POST data (with `-d`) where we include the `FUZZ` keyword in place of the password. We also have to specify a custom header `-H 'Content-Type: application/x-www-form-urlencoded'` because ffuf doesn't set this content-type header automatically as curl does.

# Finding Vhosts and Subdomains

Subdomain enumeration can be done via ffuf, you simply have to write the **FUZZ** word to the place of the subdomain. For example: `ffuf -u http://FUZZ.domain.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt`. But this command simply won't find all of the subdomains, because there can be private subdomains, so we might have to use the Host HHTP header for requests, that might be accepted by the server, with the `-fs` flag and set it to `0` for example. This method called **vhost enumeration**. 

# Proxifying ffuf traffic

We can set a web-proxy with the `-x` flag, and set the gateway, for example `http://127.0.0.1:8080`. It is also possible to send only matches for replaying with the flag `-replay-proxy`. 

