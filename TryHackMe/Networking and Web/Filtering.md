#web 
# Information

Most of challenges (like on CTFs) are quite defenseless, but let us look a real example. We make differences between client-side filtering (the browser runs it, JS) and server-side filtering (runs on the server, C#, python, ruby etc.). The server-side filtering is more recommended, because you do not have to code in front of you (still not protects us from payloads).

It only shows the file if i paste it here mer bassza az anyjat
![[Pasted image 20230910001800.png]]
# Types

- Extension Validation:

There are file extensions used to identify the file, like with _blacklist_ extensions (list of extensions which are not allowed) or _whitelist_ extensions (have a list of extensions allowed, rejects anything else). They are very easy to change, but windows still uses them (because windows is trash)

- File Type Filtering:

SImilar to the one above, but more intensive, looks the contents of the file, that if its acceptable to upload. there are 2 types of it:
	- MIME validation
		Multipurpose Internet Mail Extension types identifies files, you can see it like in urls **Content-Type: image/jpeg** e.g. But it is extremely easy to bypass, it only checks if the file was **image/jpeg**
	 - Magic Number Validation
		 This is the most accurate way of checking files, but it is not impossible to fake it. Unlike windows, unix based os-es use it.

- File Length Filtering

It controls the min. and the max. length of the file. e. g. if we want to upload a shell which is not at least 2kb, and the site expect it to be at least 2 kb, it will not let you upload the file. Same when we try to upload a too big file.

- File Name Filtering

It filters bad characters, detects if the file already exists, and then shows up an error

- File Content Filtering

Compares already set malicious files with yours, and detects if the code whether is malicious or not

# Bypass Theory

1. The first thing we want to look after when we are exploiting a site is we want to check what web frameworks does the web applications have built. A good start for this is using a wappalyzer extension or manually following the request flows, or intercepting the response with burp. Headers such as **server** or **x-powered-by** can be used to gain information about that. We are also looking for vectors of attack, like upload page etc.
2. Then we check if the site is filtered, and what does it filtered by: if it is client-side filtered, we will have an easy job.
3. We are not sure how to execute the uploaded file. Is directly runs from the uplads folder? Is it embedded in a page folder? Whats the naming scheme? Here comes the gobuster to the picture. An important Gobuster switch here is the `-x` switch, which can be used to look for files with specific extensions. For example, if you added `-x php,txt,html` to your Gobuster command, the tool would append `.php`, `.txt`, and `.html` to each word in the selected wordlist, one at a time. This can be very useful if you've managed to upload a payload and the server is changing the name of uploaded files.
4. We would expect our upload to be stopped by a server-side filter, the error message here can give a lot back
	- If the site allows to download an invalid extension then it uses a blacklist, if it fails we can expect a whitelist
	- Try to re-upload the accepted file by changing the magic number
	- Config the file length if it is not big/small enough
# Bypass Server-Side Filtering

There are two methods a server can make rules, using a blacklist or a whitelist. A whitelist checks what is required, so e.g. if it is neccesary to have a .jpg extension name, we can just rename the upload file to shell.jpg.php, and it will allow it and we will be able to upload it. In case it is using a blacklist, which basically blocks contents like .php or such variables, we can check what kind of php extension is allowed, and try to upload and run it


# Bypass Server-Side Filtering: Numeric Numbers

Bypassing with numeric number means that when we try to upload a file, it checks weather if the file that one or not (let us say it is a jpeg file), and ind not, it filters. But we can manipulate that by chaging the file. The first bytes tells us what file type is this, so when we use the **file** command, it checks them. We can find the hex numbers on wikipedia for example, and we can set the first eight letters using **hexedit** or **hexeditor**, and if we want to make it look like a jpeg file, we have to set the letters and numbers for example to **FF D8 FF DB**. You can bypess the filter by making it belive it is a file what it accepts. (search for "**xy** hex signatures")
# Bypass Client-Side Filtering

- a) _Turn off javascript in your browser_ (little chance to work, but if it works, than it is the easiest way)

- b) _Intercept and modify the incoming page_: Using burpsuite, we can strip out the js filter before the site request will be sent.

- c) _Intercept and modify the file upload_: You intercept the file upload after it has already passed

- d) _Send the file directly to the upload point_: we can avoid the whole filtering by sending the packages above the filter. Here is an example command for it: curl -X POST -F "submit:<value>" -F "<file-parameter>:@<path-to-file>" <site>. To use this method you would first aim to intercept a successful upload (using burpsuite or the browser console) to see the parameters being used in the upload, which can then be slotted into the above command.

- Exploiting a client-side filtered website via option B
first, we are going to catch our GET request in burp, then modify the code, by taking the js file type out. We can do this by selecting "Do intercept" -> "Response to this request" then we click forward.
We modify or take out/comment the js code.
![[Pasted image 20230910001411.png]]
Now we should be enable to upload any kind of files.

![[Pasted image 20230910001749.png]]

- Exploiting a c-s filtered website via option C, we change the content-type to **text/x-php**





