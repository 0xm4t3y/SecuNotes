
# File Upload Vulnerabilities

It occurs when a server allows to upload files without validating them (by name type or size). 

## Practice

`<?php echo system($_GET['command']); ?>` can be a code to list files, and to check if we have successfully uploaded the file, and it runs. This allows us to run a command via a query parameter, such as `GET /example/exploit.php?command=id HTTP/1.1`
`<?php echo file_get_contents('/etc/shadows'); ?>` e.g. to get the file which stores the passwords. 

### Flawed Type Validation

multipart/form-data is rather at a POST request than a regular text, in case of big files. In some cases, the `Content-Type` header matches the request type to an expected MIME type. Problems can arise when the header's value is trusted by the server.  Sometimes, you can manipulate it and even upload a `file.php` file, and say it is am image.


# OS Command Injection

Or **Shell Injection**, allows you to run OS commands, like a _Shell_. 
If the application implements a  product ID to the server, like `https://insecure-website.com/stockStatus?productID=381&storeID=29`, we can try to paste a command instead of the `381` or `29`

Here are some useful commands:

![[Pasted image 20240805224514.png]]
Placing the additional command separator `&` after the injected command is useful because it separates the injected command from whatever follows the injection point. With that, we're more likely to have it done. 

Sometimes, the **|** symbol can be useful as well, but we can also use **&** in many cases.

# SQLi

SQL injection is when you are able to communicate with the server's database. Using that, you can gain access to normally unauthorised files, or even can modify them. 

## Detecting Them

There are some characters, which you can type manually, or use a tool for it. 
You probably want to use **Burp Scanner**, but remember: a tester who relies only on tools, not more that the other "tool users"!
These are:
-  '
- OR 1=1
- OR 1=2
- OAST payloads 

## Retrieving Hidden Data

lets say a website has a function to a product category, to give you a gift. It would make the following request to the database: `SELECT * FROM products WHERE category = 'Gifts' AND released = 1`

We can also try to add `--` to the URL (comment indicator in SQL, this means the rest of the query is interpreted as a comment == removes it)
`https://insecure-website.com/products?category=Gifts'--` result in SQL query would be 
`SELECT * FROM products WHERE category = 'Gifts'--' AND released = 1` 
basically, we're avoiding the released flag, which allows you to display unreleased products. 

`https://insecure-website.com/products?category=Gifts'+OR+1=1--`

`SELECT * FROM products WHERE category = 'Gifts' OR 1=1--' AND released = 1` this links all item in gifts, or 1 is equal to 1. As **1=1 is always true**, the query returns all items. But be careful, if it reaches an update or delete statement, and will be true, we can accidently make data loss. 
![[Pasted image 20240806175111.png]]

we can also try **administrator'--**. When the site checks for credentials to validate them, and decide if these are right, it would look something like this: 
`SELECT * FROM users WHERE username = 'wiener' AND password = 'bluecheese'`

If you're trying with administrator, and put the two `-` symbol after it, the password check will be "commented" loooool 
![[Pasted image 20240806182021.png]]

