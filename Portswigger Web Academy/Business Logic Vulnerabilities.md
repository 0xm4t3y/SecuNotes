
# What are they?

![[Pasted image 20240906062232.jpg]]

Basically, this is the logic of hacking. You manipulate a functionality to achieve a malicious goal. It could be also called, like **application logic vulnerabilities**, it contains basically every "bug" based on logic.

# Examples

In some cases, you can simply logic them actually out. Just try to observe what's happening at the client-side, and look after unusual headers and functions.
You should always try to look it in different ways, and look after what you could use in other ways

## Product in Minus

The program will might allow you to set a negative value for a product. For example, you can order **-1** jacket, and play with the price until it reaches a minimal value. 

## Integer Overflow

The minus value is blocked. However, via brute-force or simple trying, you can see that in our page, you can maximum order 99 products. which means, we can do a brute-force attack, with **null payloads**, to reach the desired value. 
If you reach the maximum number of value, the program will start to count in minus. Then you can simply add products, until it reaches your goal (which would be a minimum price)

Because you can only set the value for one time to `99`, you would send this to intruder. 
![[Pasted image 20240906151312.png]]

You can then start to observe if the application responds in such a way, by selecting the following:
![[Pasted image 20240906151502.png]]

If the value will go under 0, you can then send as many payloads, that you can buy the product for like nothing, you have to make the balance, and calculate (in a real-case scenario)
![[Pasted image 20240906151627.png]]


## Integer overflow via e-mail registration (can be used for anything else)

If you try to register with a long email, you can see that it stores it in an integer, which can only contain at **the latest 255 characters!**. You can see that by trying with a long string, and you should see that the results. ![[Pasted image 20240908213255.png]]

Which will be
![[Pasted image 20240908213310.png]]


You can see that it has trunicated the e-mail length to 255 characters. It means, if we set an email, like `255characters-with-the-wated-email@wantedemail.itwillbetrunicated`. 

To do this, you can set the e-mail, like `lengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthlengthleng.exploit-0a0f00440323ed81803c8e0301be00a9.exploit-server.net@dontwannacry.com.exploit-0a0f00440323ed81803c8e0301be00a9.exploit-server.net`, which would then give us the results, of 255 characters, which will be: ![[Pasted image 20240908213818.png]]

(The plot is to access the admin panel, which only accepts accounts with the e-mail `@dontwannacry.com`)

!!! Conclusion: look after **what can be trunicated, and accepted by bad handling of the output!**

## Careless type of e-mail validitation

The plot is the same: the admin interface is only available for users with the e-mail _...@dontwannacry.com_. You can register an account, and you can see at the `update email` section, that it doesn't validates the input, and you can set almost anything. 

Simply registered a user, and changed the email address to what we want. 
![[Pasted image 20240908215148.png]]

From now on, I am able to access the admin panel, because of an **inconsistent security control**

## Weak Isolation on Dual-Use Endpoint

In some cases, you can simply skip a parameter, and the site will simply forward the request. At trying on this, you should be awared of the following: 

- Only remove one parameter for one time, so you can see which can be missed
- Delete the parameter, and then the name of the parameter as well. You should see different results

You have an option, to change you username: 
![[Pasted image 20240908233610.png]]

At the repeater, you can simply write the username administrator, and skip the parameter 'Current password'!
![[Pasted image 20240908233740.png]]


## Workflow validation

When working with APIs, sometimes it decides whether you're allowed to do something, or not. This means maybe if you order something, which you have enough money for on the shop, you get restricted to an API like `/order=true`. You can place this API even if you wouldn't have enough founds for it. 

You can observe when ordering something, it redirects to an API `/cart/order-confirmation?order-confirmation=true`. When ordering something else, you simply have to place this API to the URL, and you're good to go 
![[Pasted image 20240909024517.png]]

![[Pasted image 20240909024543.png]]

## Authentication Bypass

Sometimes, the website has their own rules to set permissions. For example, if there is a page, which allows you to chose your role, you might just have to drop the request, and get administrative access by default 
![[Pasted image 20240909025434.png]]

## Discount Reuse

If an API checks for a cupon's validity, It might only looks after one discount. But there can be a misconfiguration, which can allow you to send one cupon after another, for couple of times. ![[Pasted image 20240909030921.png]]

## Automatizing Sending Multiple Requests 

Use macros