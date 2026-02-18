#api #web #theory 

# Introduction

- API: **A**pplication **P**rogramming **I**nterface 

To begin being familiar with APIs, you should first identify API endpoints. It is located where an API receives a request from a website on its server. For example, the `GET` request:
![[Pasted image 20231227160916.png]]

The API endpoint for this request is **/api/books**. This result is a list of books from a library. Another API endpoint e.g could be **/api/books/mystery**, which would retrieve a list of **mystery books**. 

## Discovering API Documentation

If API doc. isn't openly available, you can still brows the applications that use the API. for example, the Burp Scanner, or via browsing manually using the Burp's browser. In this case, we're looking for something like: 

- `/api`
- `/swagger/index.html`
- `/openapi.json`

You can also use a list of common paths to find the documentation using Burp Intruder. Or also Burp scanner to crawl and audit OpenAPI documetation, or in any other format (JSON or YAML) or via OpenAPI Parser BApp/Postman/SoapUI.

## Interacting with API endpoints

If you've identified APi endpoints, interact them with Burp- Repeater or Intruder. You should look error messages and other responses closely. 

You can change the HTTP method, e.g if you've got and endpoint **/api/tasks/** you might be able to change the `GET` parameter to `POST`, so you can create a new **task**, or `DELETE`, to delete a **task**

You can automatize this using the built-in ***HTTP verbs*** list in Burp intruder

## Identifying supported content types

You can modify the `Content-Type` header, then reformat the request body accordingly. You can use the ***Content Type Converter*** BApp, to automatically convert data in the request between XML and JSOn. 
An API may be secure handling JSON data, but sensitive to **injection attacks** when dealing with XML

# Finding and exploiting an unused API endpoint

in this case, I'm adding a product into my cart. When I'm intercepting the data-flow, I can be attentive to an API, which is `/api/products/1/price`. As we're trying to switch the HTTP method from get, so we can try to manipulate this, we find out that there are two methods allowed: 

![[Pasted image 20240612210421.png]]
_Of course, in a real-case scenario, we won't see what's allowed on the website. In this case, we can send it to the burp intruder, and check what methods gives back response code 200._

As we're trying with the `PATCH` request method, we can see whats the error _"In a real case scenario, I think we can also spot it, but not in a context like 'this is wrong from you, if you want to hack our website: lol' "_
![[Pasted image 20240612210856.png]]

We don't want to modify it by hand, rather we should use an extension from the 23**BApp** store, called "content type converter"![[Pasted image 20240612211121.png]]

It already knows what we should do, to bypass the filter. Using it, and selecting the **JSON** type, it looks somehow like this:![[Pasted image 20240612211257.png]]

From the response (_still, in a real case scenario, we probably have to brute force it as well_), we know that we should set the price.

The next error is that, we should also set a non-negative value, which will be 0. As soon as I sat it all, it gives me back the following: ![[Pasted image 20240612211549.png]]

As we sent this kind of request, we can see that the amount is 0$ from now. ![[Pasted image 20240612211735.png]]

Congrats! You've just exploited an API endpoint. 

## Finding hidden parameters 

We would use the burp intruder for this, as I mentioned. Also pretty good to know that the **Param miner BApp** burp extension, which enables you to guess up to 65,536 param names per request. You can also use the **Content discovery tool**, which enables you to discover content that isn't linked from visible content. 

## Mess Assignment Vulnerabilities

Also known as **auto-binding** can accidently create hidden parameters. It occours when frameworks automatically bind request to an object. An example:
![[Pasted image 20240615224351.png]]

First, you should check if you can modify it by:` { "username": "wiener", "email": "wiener@example.com", "isAdmin": false, }`

If it accepts it, it gives back true or false, if it doesn't, it'll look like this: `{ "username": "wiener", "email": "wiener@example.com", "isAdmin": "foo", }`

#### In practice:

When ordering the jacket, it sent me back that I don't have enough credit. I captured the packet modified the `POST` request into a `GET`. By that, I saw what options where there. I changed the discount value from 0 to 100, and that's it. But first, I didn't know if i was doing it right, so to avoid that, you can simply check it by adding an invalid value "x" instead of "100"

## API securing

When designing APIs, make sure that security is a consideration from the beginning. In particular, make sure that you:

- Secure your documentation if you don't intend your API to be publicly accessible.
- Ensure your documentation is kept up to date so that legitimate testers have full visibility of the API's attack surface.
- Apply an allowlist of permitted HTTP methods.
- Validate that the content type is expected for each request or response.
- Use generic error messages to avoid giving away information that may be useful for an attacker.
- Use protective measures on all versions of your API, not just the current production version.

To prevent mass assignment vulnerabilities, allowlist the properties that can be updated by the user, and blocklist sensitive properties that shouldn't be updated by the user.

# Server-side parameter pollution

There are internal APIs that aren't accessible from the internet by default. Server-side parameter pollution occurs when a website embeds user input in a server-side request, to an API endpoint, **without encoding**. Via that, you can manipulate or inject parameters, which can enable:

- Override existing parameters.
- Modify the application behavior.
- Access unauthorized data.

## Testing it in the query string

To test it, place query syntax characters (`#`, `&`, `=`) in your input to see how the application responds. 

-  #
Let's say there is a vulnerable app, that allows you to search for other users based on their username. The search would look like `GET /userSearch?name=peter&back=/home`. 
If we want to test if the site is vulnerable, we would write something like `GET /users/search?name=peter&publicProfile=true`. 

Review the response to see if the query has been truncated. If it gives back `peter`, the server-side query may have been truncated. If it gives back an `Invalid name`, the app may have treated foo as part of the username, this means that the server-side request may not have been truncated. So if you are able to truncate the request, this removes the `publicProfile` field to be set to true. **We should always check if we can view private users with this.** 

- &
You should also try using the `&` character to attempt to add a second parameter. For example, try `GET /users/search?name=peter&foo=xyz&publicProfile=true`. Then check the response. If it is unchanged, the parameter was injected... but ignored by the application. 

- valid parameters
If you can modify the query string, you can attempt to add a second parameter. For example, if you've identified the `email` parameter, you could add it to the string as  `GET /userSearch?name=peter%26email=foo&back=/home`, or `GET /users/search?name=peter&email=foo&publicProfile=true`. 

- overriding parameters
To confirm if the app is vulnerable, you should try to override the original parameter, first, with the same name. Then E.g `GET /users/search?name=peter&name=carlos&publicProfile=true`. The impact of these 2 `name` parameters decides, how the app will react: 

1. PHP parses the last parameter only. This would result in a user search for `carlos`.
2. ASP.NET combines both parameters. This would result in a user search for `peter,carlos`, which might result in an `Invalid username` error message.
3. Node.js / express parses the first parameter only. This would result in a user search for `peter`, giving an unchanged result.

If you can override the original parameter, you may be able to exploit. For example, try to add `name=admin` to the request. This may enable you to log in. 