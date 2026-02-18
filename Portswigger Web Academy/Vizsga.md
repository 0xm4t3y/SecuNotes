If you see a function, while burp is scanning, you should read the source code of the functions, to see what they do. Then try them out, and observe it's behavior in burp. You should send the suspicious URL's to the repeater and try to exploit them!



# Path traversal

It can be seen by looking after lines, which are references to a file, in their directory. 
If you see something, like **"?filename=1.jpg"**, you should run a brute force attack, using the built-in wordlist in burp pro: (**Fuzzing - path traversal**)
[[Path Traversal]]

# SSRF

If you see something that refers to an inner URL, e.g **stockApi=http://stock.weliketoshop.net/,** in the request, you might be able to connect into their inner system, or at least make request torwards them. Also search for URLs that can be prefilled with parameters, so you can use a PoC. Another thing you should look after, is the **REFERER:** header. You can even check blind SSRF with it. Burp scanner would probably find it
[[SSRF]]

# Authentication Vulnerabilities

As long as you see a suspicious cookie, or code while browsing through the simple ways to log in (observing the requests and responses while trying to log in, reset passwords etc.) you should be careful. You can also try to brute force, and see if you can bypass it 
[[Authentication Vulnerabilities]]


# OS Command Injection

You should look after references to a command name, for example, a `counter.pl`, but you should try at everywhere you see possible vulnerability. For example, at a feedback session, you'll might be able! try the && and || with regular and OAST techniques as well!
[[OS Command Injection]]

# File Upload Vulnerabilities

Observe the process when a file (avatar e.g.) is being uploaded. Try to upload spicy stuff as well
[[File Upload Vulnerabilities]]

# CSRF

If the method of changing something trivial, only relies on a CSRF token to validate the user, it can be used to send it as a link, and get those changes from another user from them.  
(not done yet)
[[CSRF]]


# XSS

If some text gets back to you, you should search after it via the **Inspect** page. Then you should see how the code processes your input, and you can try to brake out of it! You can also try with basic params (`'`, `"`, and a script tag, to see how the server responds, but important to analyze the source code!)
(not done yet)
[[XSS]]


# Clickjacking

Always check if you can prefill inputs, using a param, and setting a value that you want to change. But that can also be CSRF, watch out for that!   