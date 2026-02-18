#web #osint #enum 

# Introduction

"Web Content" could be anything on the web, from files to a website feature. 

We can use 3 main methods for content discovery:

- Manually
- Automated
and 
- OSINT 

## Manually

Manual discovery includes the following: 

1. looking after the robots.txt
2. discovering the favicon
	the favicon can show us which framework was the website build up with. If you curl the favicon's file, and get it's hash (`curl https:/asd/favicon.ico | md5sum`), you can check if you can find the framework with it, using [https://wiki.owasp.org/index.php/OWASP_favicon_database](https://wiki.owasp.org/index.php/OWASP_favicon_database)
3. looking after the sitemap.xml
4. HTTP header discovery
	using the command `curl <website> -v`

## OSINT

1. Google dorking
 if we are looking for credentials, we can use filters, such as *site:asd.com admin*

|            |                    |                                                              |
| ---------- | ------------------ | ------------------------------------------------------------ |
| **Filter** | **Example**        | **Description**                                              |
| site       | site:tryhackme.com | returns results only from the specified website address      |
| inurl      | inurl:admin        | returns results that have the specified word in the URL      |
| filetype   | filetype:pdf       | returns results which are a particular file extension        |
| intitle    | intitle:admin      | returns results that contain the specified word in the title |
2. Using wappalyzer
3. Using a wayback machine  ([https://archive.org/web/](https://archive.org/web/)) 
4. Using github
a **version control system** that tracks files in a project![[Pasted image 20240528224615.png]]

5. S3 buckets
	 Amazon AWS provides a storage service, where the template of an s3 bucket is 
	[tryhackme-assets.s3.amazonaws.com](http://tryhackme-assets.s3.amazonaws.com/

