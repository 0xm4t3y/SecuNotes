
# Obfuscate Payloads Using Encoding

Clients and Servers use encodings to pass data between systems, which means they should know to decode as well. The decoding process depends on the context in which data appears. (a query parameter is URL decoded from server-side - text content of an HTML element is decoded by client-side)

The first thing you want to think, is where exactly your data is being sent, so you can guess how you should encode!

## URL Encoding

The `&` symbol is often used to deliver more parameters, in one query string. But what happens, when the user tries to search, after e.g "Fish & Chips"?
The site automatically encodes the symbol, via URL encoding!

`[...]/?search=Fish+%26+Chips`

The back-end in most cases, only processes after the data is being sent. It means, if we encode with the right algorithm, we're might be able to inject codes, that are blacklisted by default.


But what happens, when the **WAF decodes the value**? That is when **double encoding** takes place. As most WAF only decodes this once, it might not consider our input malicious!

## HTML Encoding 

In HTML documents, some characters needs to be escaped or encoded, so the browser won't translate it. This is done by replacing these characters with a reference, and close it with `&;`

In case we use a name for the reference, it can look something like `&colon;`
This represents a colon character!


This will be also decoded by the server-side, which can be used to hide it from defences. Let's say a website has blacklisted the `alert()` payload. In this case, you could encode only the `a` character, so it wouldn't find a match with `alert` (200iq)

`<img src=x onerror="&#x61;lert(1)">`

#### Leading Zeros

When using **decimal** or **hex-style HTML encoding**, you can _optionally_ include a number of zeros. Some WAFs fail to manage this, so it can worth a try!

If your payload gets blocked after HTML encoding, you're might be able to evade the filter just by adding some zeros before the code line: 

`<a href="javascript&#00000000000058;alert(1)">Click me</a>`

## XML Encoding

XML stands near to HTML, and also supports the same numeric escape characters. This can allows you (like in HTML) to decode the given value not from client-side, but from the server itself. 

Consider a filter that blocks the `SELECT` keyword in an SQL request. An example request could be

```XML
<stockCheck>
	<productId> 
		123 
	</productId> 
	<storeId> 
		999 &#x53;ELECT * FROM information_schema.tables 
	</storeId> 
</stockCheck>
```

#### Filter Bypass Via XML Encoding

As trying with a simple SQLi attack using Intruder, we can observe a critical message:
![[Pasted image 20241025171719.png]]

It means the server is using some kind of validation, AKA blacklist/WAF
The server sends it via XML, so we can try to **HTML encode** it's value that we suspect triggered the algorithm.

![[Pasted image 20241025171951.png]]

Which gives us back the unit numbers and the `null` value (which we selected)
![[Pasted image 20241025172042.png]]

Another way to encode our values is **XML entities**! (see https://portswigger.net/web-security/xxe/xml-entities)

For this, an extension called `Hackvertor` can be pretty useful! Encode it via **dec_entities/hax_entities**!
![[Pasted image 20241025172936.png]]
![[Pasted image 20241025172042.png]]
This also encodes our value, and it's more comfy. 

From the lab description, we know that the site has a table, called 'users'! Lets try a request that selects every username and password paired using one SQL PoC:

`1 UNION SELECT username || ':' || password FROM users`
(We also set a `:` separator between the pairs, but if that gives error, try with `~`)

Which gave back when encoded
![[Pasted image 20241025173251.png]]

## Character Escaping

#### Unicode Escaping

Unicode escape character starts with `\u` and followed by the four-digit hex code of the character. E.g if we want an `a` letter, the unicode would be `\u0061`!

ES6 also supports curly braces: `\u{61}`

These strings are mostly decoded by programming languages, which can set the thought to use it for **XSS**!

For exampe, if your input is passed to the `eval()` sink, try to escape it using this technique!
It would look like `eval("\u0061lert(1)")`
The unicode escape sets it's value to a new line, causing a perform of a **DOM-XSS**, using line-braking!

However, the result will cause syntax error :c
Note that ES6-style unicode escapes also allow **leading zeros** (check the title HTML encoding). Some WAF's still can be fooled using this technique, definitely worth a try!

See an example: 
`<a href="javascript:\u{00000000061}alert(1)">Click me</a>`

#### Hex Escaping

Another option can be hex escapes, which represent characters using their hexadecimal code point, prefixed with `\x`
E.g the `a` letter's hex number is 61, so the hex escape value would be 
`\x61`

Which can be used to brake-out and encode, optimally causing WAF bypass:
`eval("\x61lert")`

Sometimes also try SQL statements in a similar manner, using the prefix `0x`
E.g `SELECT` would look  `0x53454c454354`

#### Octal Escaping

It works basically the same way as hex escaping, except character references, which relies on not **base-16**, but **base-8** numbering system!

These are prefixed with `\`
meaning the `a` is represented by `\141`

`eval("\141lert(1)")`

## Combined Encodings

You can combine encodings to hide your payloads behind **multiple layers of obfuscation**! 

Let's consider the following `javascript:` reference:

`<a href="javascript:&bsol;u0061lert(1)">Click me</a>`
Browsers will first HTML decode, resulting a `\`. This has affect of turning that into a valid unicode letter.

`<a href="javascript:\u0061lert(1)">Click me</a>`
Then the unicode will be decoded, causing a functioning XSS payload:

`<a href="javascript:alert(1)">Click me</a>`

Be aware, that you have to understand which decoding is performed on your input, and in what order!!!
(Got no idea how, use google)

## SQL CHAR() Function

It's not strictly a form of encoding, but in some cases, it can be use to obfuscate your payload using the `CHAR()` function. 

This accepts a single decimal or hex code, and returns the matching character. Hex codes **must be prefixed with `0x`**

E.g both `CHAR(83)` and `CHAR(0x53)` will return the letter `S`!

Consider the `SELECT` function, if that is blacklisted, you can try 
`CHAR(83)+CHAR(69)+CHAR(76)+CHAR(69)+CHAR(67)+CHAR(84)`

It's processed when sent to the SQL, and will dynamically construct the `SELECT` keyword!

# Using Burp Scanner During Manual Testing


https://sansorg.egnyte.com/dl/x19ByeTOpS