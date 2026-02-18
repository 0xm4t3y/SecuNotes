
![[Pasted image 20241028013759.jpg]]


The basic logic behind OAuth 2.0, is to grant access to a website, without exposing their login credentials. 
Let's say you've just downloaded an game, and you wan't to choose the option _login with facebook_. In this case, the site redirects you to facebook, and requests you to log in. After it's done, the facebook sends a **token** back to the application, rather than just exposing your credentials to it. 

# Grant Types

OAuth 2.0 grant type, or "OAuth flows" determines the order of the steps, ergo how the application processes this 