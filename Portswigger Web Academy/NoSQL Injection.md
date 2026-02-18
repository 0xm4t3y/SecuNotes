![[nosql-injection-graphic.svg]]

Basically the same as SQLi, the difference is the language. It can allow you to 
- Bypass authentication or protection mechanisms
- Extract or edit data
- Cause a DOS
- Perform a RCE

# Types

You can use 2 types of injection: 

- Syntax injection: When you brake the query syntax and inject your own
- Operator injection: When you can use query **operators** to manipulate queries

## Syntax Injection

You can test it by the input fields, and try submitting fuzz strings and special characters, that triggers a database error.
If you know the **API language** of the website, you can select your fuzz strings regardless of that


1.  **Determine Which Characters Processed**

Let's say you send a request to a MongoDB query, which processes it like the following:
`this.category == 'sold'`

If you check what happens, when you type an escape character (`'`), it may responds with a syntax error. (`this.category == '''`)
You can confirm this, by submitting a **valid** query string, e.g an escaping quote:
`this.category == '\''`

If this doesn't cause a syntax error, it can mean the application is vulnerable!



2. **Confirm Conditional Behavior**

After detecting it, the next step is to decide if the condition gives back with a true or false condition.

The false could be `' && 0 && 'x`, which would look like 
`https://insecure-website.com/product/lookup?category=sold'+%26%26+0+%26%26+'x`

And the true basically the same, but with a `1`: `' && 1 && 'x`, which in practice:
`https://insecure-website.com/product/lookup?category=sold'+%26%26+1+%26%26+'x`

If the response will be different, it means the false condition impacts the query logic. This means
our request impacts a **server-side query!**



3. **Overriding Existing Conditions**

Now you identified if you can manipulate the server-side query (or _influence boolean conditions_), you can attempt to override existing data. E.g inject a JS condition that will always be true:

`'||'1'=='1`
or
`'||1||'`

Our request would look like 
`https://site.com/lookup?category=sold%27%7c%7c%27%31%27%3d%3d%27%31`

This makes the following request in MongoDB:
`this.category == 'fizzy'||'1'=='1'`

As the injected condition is **always true**, it returns all items. This allows you to e.g login bypass, or view hidden stuff from the database!


- Also note that MongoDB ignores the rest of the query, after a **null character!**

Let's say a category-released check function: the NoSQL query would be 
`this.category == 'fizzy' && this.released == 1`

The `this.released` parameter is used to set also, that if you can reach it. If you'd add a **0** to the end of the query, after you broke out of the request, in a syntax as `%00`, that would give back that the release check wouldn't run, so It would give us back, even if it's **not yet released.** 

After injecting a line break, and the zeros, (`?category=fizzy'%00`), the NoSQL query would change to 

`this.category == 'fizzy'\u0000' && this.released == 1`

### Detecting in Practice

When you suggest the site is using the DB, and trying with just a single `'`, you can see the apoplication, well, responds quite unusual:
![[Pasted image 20241027172726.png]]

Even tells us their internal system's port, which MongoDB runs on. Now let's try to check if it responds differently to true or false statements:

When we regularly try to inject a code, even if it works, only gives back 3 items. It probably means that the NoSQL query contains something after the request like `results.limit == 3`. We want to escape this whole sentence, so we have to try to work with it as an **integer**, and as a **string** as well

We know that the query uses the `'` symbol to store the request: after we brake out of the request, and set up a true sentence, we don't have to close it: the query will do it itself.

For more explanation, view the following video about [NoSQL injection Detecting](https://youtu.be/Z1eaH0zi7mk)

## NoSQL Operator Injection

Some default operators are:

- `$where` - matches documents that satisfy a JS expression
- `$ne` - stands for **not equal**
- `$in` - matches the values in an array
- `$regex` - selects documents where match with your regexp!

### Submitting Query Operators

In JSON messages, you can insert query operators, as **nested objects!** (many in one)

For URL-based inputs, `username=wiener` becomes `username[$ne]=invalid`. If username **IS NOT** equal to invalid, it will become true, so the 2 above are the same

In JSON format, it would look like `{"username":"wiener"}`, which is equal to 
`{"username":{"$ne":"invalid"}}`


If these doesn't work, try with the following:
- Convert the request method from `GET` to `POST`
- Set the `Content-Type` header's value to `application/json`
- Add JSON to the message body
- Inject query operators in the JSON

_It is practical to use the `Content Type Converter` extension for that_

### Detecting in Practice

Consider a login process, uses the following JSON request:
`{"username":"wiener","password":"peter"}`

1. Test **each input** with a range of operators. E.g testing the username input would look like
`{"username":{"$ne":"invalid"},"password":"peter"}`
_If the username is **not equal to** invalid, then it is equal to valid, and the statement will be as true, as if we would have given the right credential!_

You can try the same with the password field. But in that case, if you gave both just a valid request, you will be logged in as the **first user in the collection!**

2. To be more specific, set a payload that contains multiple possible usernames. E.g 
`{"username":{"$in":["admin","administrator","superadmin"]},"password":{"$ne":""}}`
_This would give back the values of that contains the usernames, and where password is **NOT equal to** emptiness, which will be probably true!_ 


In action, we can see as trying with the query operator, 
![[Pasted image 20241028011451.png]]

![[Pasted image 20241028011504.png]]
That our login has been successful, meaning the site is vulnerable.

As we're simply trying with the usernames `admin` or `administrator`, will give back a `200` code, that the user doesn't exist. Now, you can either try to brute-force the username using the `[]` columns, but in case of a specific username, you'll have a pretty low chance to guess it.

As neither this worked, you should look up on the website 
https://www.mongodb.com/docs/manual/reference/operator/query/
for more operators!!!

Lets also try to inject the possible admin usernames, using the operator `$regex`:
We don't know if after the admin name, they have some special identifier, which is kinda common. 

For this reason, you want to try to guess the username, by the following request:
![[Pasted image 20241028012501.png]]


You want to finish this room, under the url:
**https://portswigger.net/web-security/nosql-injection !**