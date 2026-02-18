#enum #osint #web 
# Introduction

It is the process of finding subdomains, using 3 common methods:
- Brute Force
- OSINT
- Virtual Host

## OSINT

##### SSL/TLS Certificates
When a CA (Certificate Authority) takes part in creating the SSL/TLS certification, CA's take part in CT (Certificate Transparency) logs. We can view these certificates, by searching the domain on websites, that shows the cert logs. There are 2 websites for this:
 [https://crt.sh](http://crt.sh/) and [https://ui.ctsearch.entrust.com/ui/ctsearchui](https://ui.ctsearch.entrust.com/ui/ctsearchui)

#### Search Engines
When searching for a domain, you can use "* *"  to look for any subdomains 
for example, if we want to search of * *www.**anything.com, we can simply search for 
site: * .site.com, and it will give us all of the results. csak ez egy fosadek, es nem tudok rendesen csillagot irni

#### DNS Bruteforce
We can also brute force it with a tool like **dnsrecon** with a command e.g: `dnsrecon -t brt -d `

#### Using Sublist3r
You can also use another kali-built-in program, called **sublist3r**. You can find it on github 

