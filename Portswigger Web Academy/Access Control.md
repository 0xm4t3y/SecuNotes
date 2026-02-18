![[access-control.svg]]

Access Control is the process that decides who or what is authorized to preform actions, and to access resources. This stands upon 3 things:

- **Authentication** confirms that the user who they say they are
- **Session management** identifies which HTTP requests are being made by the same user
- **Access control** determines whether the user is allowed to perform something (authorization)

# Broken Access Control

BAC is basically the lack of one of the basic requirements shown above. 

## Practical

### robots.txt

The file robots.txt can contain sensitive information about what shouldn't a normal user see. If it's available for the public, it can lead us even to an unprotected admin functionality. E.g: 
![[Pasted image 20241015132123.png]]

### Viewing the source code after references

In some cases, these information are not guessable for normal users. However, if anything refers to that, from the source code, we can still reach it. ![[Pasted image 20241015132611.png]]

### Securing via parameters

In some cases, the user role is defined by a request parameter. In this case, we can escalate our privileges vertically, by simply modifying a value:
![[Pasted image 20241015132946.png]]




In some cases, when we send our request to change something about us, it also sets some security roles. In this case, we are might be able to modify the request, and set the parameters we want to add. 
E.g when changing email address, the response contains that our role ID there sets
![[Pasted image 20241015133924.png]]

We simply have to apply that roleID in our request, below the requested email. The request would look something like 
![[Pasted image 20241015134046.png]]

Our panel would then look:
![[Pasted image 20241015134232.png]]


### URL Based

`DENY: POST, /admin/deleteUser, managers`

This basically **DENIES** access to `POST` method on the URL `/admin/deleteUser`, for users who's are not in the **managers group**!

To do this, some applications frameworks support various HTTP headers, that can be used to **override the URL** in the original request (The whole thing depends on one specific header!), such as `X-Original-URL` and `X-Rewrite-URL` are working together!

In case we are might be able to set the original using the following request:

```HTTP
POST / HTTP/1.1 
X-Original-URL: /admin/deleteUser 
...
```

#### Practical

In case we have a page which has an access deny, use the header `X-Original-URL: ` and set it's value to the requested site. 
E.g load the default site, and try to set the parameter to `/admin` or whatever is forbidden (hehe) to enumerate the exect value.

Modify this: 
![[Pasted image 20241016153814.png]]
To this:
![[Pasted image 20241016153902.png]]

It should be at the admin page, without being authenticated. BAC!
![[Pasted image 20241016154007.png]]

#### A turpissag

We want to send our request to the **API `/admin/delete`**, but the `username=...` is just a function, which has many usernames (in this case), so probably won't contains carlos's API rule as a **DENY request** lol. 
The request should look like:
![[Pasted image 20241016155734.png]]

### Method-based 

The method-based access control also can be circumvented (Like URL-based **DENY**) Here is how:

This method requires us to know the admin credentials, or lots of searching, because the request is more complex:

![[Pasted image 20241016160435.png]]

We know there is a role, but that role might be only DENIES the requests to `POST` request (for example). Which mean we could try with a **random header**

![[Pasted image 20241016161612.png]]
which seems to be allowed

send the request with the same admin parameters(`admin-role` and the parameters, values), which then would look like a following: 
![[Pasted image 20241016164220.png]]