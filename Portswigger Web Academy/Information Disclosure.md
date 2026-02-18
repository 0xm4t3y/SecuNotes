
![[Pasted image 20241017000909.jpg]]


It is an essential skill for a good tester. It is also known as **information leakage**, is when a website reveals sensitive information to their users. These can be:

- Data about other users, such as usernames or financial information
- Sensitive commercial or business data
- Technical details about the website and its infrastructure

# Examples

- Revealing names of hidden directories, structures via a **`robots.txt`** file, or directory listing
- Providing access to the **source code**, files via temporary backups
- Explicitly mentioning database table or column names in error messages
- Unnecessarily exposing highly sensitive information, such as credit card details
- API keys, IP addresses and database credentials in the source code
- Giving information about resources or usernames

# How to Find Them

The key here is to being able to recognize interesting information while enumerating, and to not miss anything!

Some practical examples:
- **Fuzzing:** using a tool such as gobuster or ffuf, or the Logger++ extension from BApp store
- **Using Burp Scanner:** looks after sensitive information and can be used with a right click
- **Using Burp's engagement tools**: has interesting features, worth looking after it!
- **Engineering informative responses:** E.g trying with invalid responses to see error messages

# Practical

- Always check the `/robots.txt` and `/sitemap.xml` files manually!
- Also read the source code, and look after **developer comments** and references to **other hidden directories**!
- Check what request methods are available, and if you can use **TRACE**!
- Manually look after the `.git` directory!
- Error messages can leak the **correct input** which it waits for, and version numbers (which you can look after exploits)!
- In case it is using a public source code, you can study it and build an exploit (ezt meg nem most xd)

## Error messages

In this case, the burp's audit found that it has a pontential XSS. Which then even told me their version number, but it can even lead us to a **RCE**!
![[Pasted image 20241017005602.png]]


## Debug Data

A simple ref to an additional file, which contains many sensitive information
![[Pasted image 20241017005929.png]]


## User Account Pages

`GET /user/personal-info?user=carlos`. This request is an example, if the access control is wrong, we can get other peoples sensitive data



## Source Code via Backup Files

We get the information from the `robots.txt` file:
![[Pasted image 20241017010652.png]]



## Insecure Configuration

Using the HTTP ****`TRACE`**** method you can observe what fields does it wait for to fill. 
In this case, the file has shown an information about a critical parameter:
![[Pasted image 20241106234916.png]]
Notice the header it's waiting to fill

You can set it's value to their local e.g and be authenticated by only a parameter!

## Version Control History

It is needed for a website to be developed. Git is also a VCS!
Let's use a git editor, e.g. **Git Cola**! It allows you to modify the codes. You can then undo the last git and get back the original value
![[Pasted image 20241017014835.png]]
Gives us back:
![[Pasted image 20241017014857.png]]

# How to Prevent Them

It can be tricky, because of the huge variety of ways they can occur. However, here are some examples:
- Make sure everyone who is developes the site, knows what information considered **sensitive**!
- Audit any code as part of your QA or build!
- Use generic error messages! _Confort != Security_
- Double-check that developer features are disabled in the production environment. 
- Make sure you understand what you implement to your code! Take time to disable features and settings you don't need!