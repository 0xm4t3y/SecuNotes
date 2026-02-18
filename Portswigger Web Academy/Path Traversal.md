
Or directory traversal, enables us to read files on the server's application. Or maybe, even to modify them, allowing us to create a reverse shell.

# Reading Files

If an app tries to load an image, in a way like "`<img src="/loadImage?filename=218.png">`", which references by just a filename that it is stored in their base, and it has access, we should take a look at other files as well. E.g. in this case, we can try to load `https://insecure-website.com/loadImage?filename=../../../etc/passwd.

Because the `loadImage` function as a source, can be used as a **URL parameter**, we can implement this. So we should always check if `../../../etc/passwd` gives answers, and if not, we should try it as well, with windows location `..\..\..\windows\win.ini. 

# Common Obstacles Bypassing

1. In an application blocks directory traversal from user-supplied filename, you should also try to set the whole path (`/etc/passwd`) to directly reference a file, without any traversal sequences. 

2. In case of a blacklist, when you are unable to use the basic `../` syntax, you still might be able to use traversal sequences, ergo, `....//`, `....\/`, `..././` (if the blacklist takes out the connected `../` it sees) or `..;/`.  They're basically equal to `../`, but we changed their syntax. 

5. In some cases, when a `multipart/form-data` request strips the directory traversal, you can try **URL encoding**, or even double encoding! It means that the ../ would be `%2e%2e%2f` and `%252e%252e%252f`. You can also try **non-standard encoding**, such as `..%c0%af` or `..%ef%bc%8f` which may also work. 

_In Burp Suite Professional, burp intruder has a predefined payload list: **Fuzzing - path traversal**._
![[Pasted image 20240807201007.png]]

4. The application may requires the user-supplied filename, and must contain the default folder (maybe because of a whitelist). In this case, you should try the following: `filename=/var/www/images/../../../etc/passwd`.

5. The whitelist may sets an expected file extension, such as `.png`. In this case, we could use a null byte, to terminate the file path before the extension. It would be `filename=../../../etc/passwd%00.png`.
# Preventing an Attack

The most effective way to prevent path traversal vulnerabilities is to avoid passing user-supplied input to filesystem APIs altogether. Safe ways can be 
- Validate the user input, before processing it, with a whitelist. 
- Verify that it only contains permitted content, e.g. **alphanumeric characters only**.
- After validating the input, append it to the base directory, and then use a plaform filesystem API to normalize (or canonicalize) the path. Then check that the canonicalized path starts with the expected directory. Here is a java example:

```Javascript
File file = new File(BASE_DIRECTORY, userInput); 
if (file.getCanonicalPath().startsWith(BASE_DIRECTORY)) { 
	// process file 
}
```

