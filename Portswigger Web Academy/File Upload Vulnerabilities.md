f
If you can upload an application, and the server allows you to upload contents, it can even lead us to remote code execution. This kind of weak management is called: **File Upload Vulnerability**




It's availability depends on two key factors:

- Which aspect of the file is **not properly validated**: it's size, type, content, hex value and so on
- What **restrictions** are imposed on the file once it's updated (what can it allow)



Regarding to it's [[#Impacts]], it's pretty uncommon for a site in the wild, to have no defense at all. It's more likely, to have some **special validation** mechanism the developer creates, and those filters can might be bypassed. 
# Impacts

## Filename

If the filename isn't validated properly, that can allow you to **overwrite** by uploading it with the same name. 

If the site is also vulnerable to **directory traversal**, you might upload files to other locations (overwrite the index.html for instance)

## File Size

If the file size validation fails, it can allow a form of DoS attack, whereby the attacker fills the available disk space


## File Type

If the file type isn't validated properly, it can allow you upload a file, containing a code.
By using the same file type the server uses, it can allow you **command execution**!


# Some Basic Understanding


Before trying with any techniques, you must know some basics about how do web servers actually **handles request** for different files


- If the file is **non-executable**, such as an image, or a static HTML page, the server might just sends the content in a **HTTP response**
- If the file type is executable, AND the server is **configured to execute** it, the output can be in the HTTP response. 
- If the file is executable, but the server is **not configured to execute**, that probably brings an error. In some cases, the contents may still be available, if there's any 


# Deploying a Simple WebShell

In case of a php file, it can contain `<?php echo file_get_contents('/path/to/target/file'); ?>` to get access to a specific **file's contents** (Carlos's secret e.g)



If you want to be more effective, you can use the command `<?php echo system($_GET['command']); ?>` for **RCE**!
![[Pasted image 20241105074309.png]]


This even allows you to deploy commands as you want, using the _command_ parameter. A request would look like this: 
`GET /example/exploit.php?command=ls HTTP/1.1`
![[Pasted image 20241105074437.png]]


# Bypassing Techniques



## Changing the Header

In some forms, it can be enough to change the value of the header,
called `content-type`!


In some cases, you can make it work by setting it's value from 
- `multipart/form-data`  or  `application/x-php` **to**
- `image/jpeg` or `image/png`

As you can see, images are **white listed**
![[Pasted image 20250613135940.png]]![[Pasted image 20250613140059.png]]


So simply change the content-type value to an image
![[Pasted image 20250613140218.png]]
![[Pasted image 20250613140233.png]]



## MIME Type

It's better to not allow to upload a file in the first place. But if it happened, it can be a 2nd line of security to not let it to be run. 


This can be done by checking it's mime type. This **prevents you** from creating a web shell, but can allow to **leak source code**! 


## Using Path Traversal and Encoding


If the site has strict roles in the `/uploads` directory for instance, you can bypass that by uploading somewhere else!
Web servers often use the `filename` field in request to determine the name and the location of the uploaded file. 




You can try to upload a file as `../file.php`, so it gets other permissions than the desired. 
If you simply upload it, it will might be processed as a text file, and **not as an image**. 
![[Pasted image 20241105075720.png]]
This is probably because, the site has some **strict rules** inside of this directory. 



As the simple `../file.php` is placed in the same directory, we can think it has some implementations against directory traversal attacks.
![[Pasted image 20250613142929.png]]




However, if it's weak, a simple encode mechanism can be enough to bypass this:
![[Pasted image 20250613141835.png]]



## Changing a Directory's Permission  


First, observe how the site responds to a php file upload
![[Pasted image 20250616135514.png]]


The site has some rules regarding to it's upload functionality. 




Take a look at what the server is running as:
![[Pasted image 20250616135810.png]]



As we know, Apache servers are using a file called `.htaccess` to create rules. 
![[Pasted image 20250616140125.png]]
What if we try to upload this file, with our rules?




Let's upload a `.htaccess` file, to run `.t0m4` files as they are PHP files!
![[Pasted image 20250616140929.png]]


So if we're now trying to upload a `.t0m4` file, it will run as a **PHP code**, thanks to the `.htaccess` file we made an exception with. 
![[Pasted image 20250616141353.png]]





**CONCLUSION:** always check what server is running, so you can look after the restriction mechanism.  (e.g if the server is apache, the rules are probably set in the `.htaccess` file.)







## Obfuscating File Extensions


Another way is to **blacklist specific type** of files, (`php` for instance) but it's almost impossible to block every possible working file extension (such as `.php5` or `.shtml` )


Many developers on specific servers, can also create **special configuration files** to override or add one of the global settings. (If you are from `X` ip, you can access /admin)
Apache servers e.g will load a dir-specific config from a file called `.htaccess`, if it exists.



- Case sensitive: if the blacklist is case sensitive, `pHp` might not be recognized as `php` 
- Missing extension: if all items given manually, `pHp` might be triggered, but not `php5` e.g
- Multiple extensions: add another extension `file.php.jpg` (will be either php or jpeg)
- Trailing Characters: some components will ignore whitespaces, dots and suchlike `file.php.`
- Encoding: or double encoding dots(`.`), and slashes(`\/`). If it's only decoded on the server side, it can be obfuscated `file%2Ephp`
- Encoding: add semicolons (`;`) or URL-encoded **null byte characters** (`%00`) before the file extension (`file.asp;.jpg` or `file.asdp%00.jpg`) so if the validation is PHP or Java, but the decode is benig processed by C, can cause bypass
- Encoding: try **multibyte unicode** characters (a . would be `xC0 x2E` or `xC0 xAE` == `x2E`) 
- Extension stripping: if the website simply removes the extension name (`.php`), you could try sm. like `file.p.phphp`
- Size check: if the application verifies the type by it's size (php files are pretty empty), you can modify the size
- Magic Bypes: if the app validating by bytes in the header or footer (looking for first bytes, in case of JPEG: `FF D8 FF`)
- 