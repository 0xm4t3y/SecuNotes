
**Insecure Direct Object References** are a type of access control vulnerabilities, and can be found many ways. Let's say you want to access a website, and you find this url: 
``https://insecure-website.com/customer_account?customer_number=132355``

It means that it probably touches into a database, which contains the customer information. In our case, we had a `/donwload-transcript` API, which allowed you to download your conversation. 

When trying to reach that file, you can notice that the request saying the text file name, with a based name on a number. If we send a request to that same URL, using another file number, we might get other's chat history