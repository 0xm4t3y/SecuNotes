#web #enum 

# Introduction

A basic tool to crack credentials, such as ssh, ftp, http and mutch more. 

# Usage

we have to set at least two flags, `-l` for the username, and `-p` for the password. If we want to set a wordlist to them, we have to write their capital letters (`-L` and `-P`). After that, we set the method and the target. In case of ssh, this would be the flag: `ssh://<IP>`. The example command for an ssh crack is `hydra -l user -P /usr/share/wordlists/rockyou.txt ssh://192.168.0.1`. 

For http, it works a bit different. We have to take a look and check whether it is a POST or GET method, and set the flag `http-post-form` or `http-get-form`. then, we set the url login details, and some default stuff to the hydra, which would look like `"login.php:username=^USER^&password=^PASS^:S=Logout" -F`
The S is is the flag we use, when we are logged in, this is the accept flag. the example command would look like `hydra -l user -P /usr/share/seclists/Passwords/Common-Credentials/best110.txt 192.168.0.1 http-post-form "admin/login.php:username=^USER^&password=^PASS^:S=Logged" -VFvv.` We can also set the flag `-s` to set the port, if it is not on its default.