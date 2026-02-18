#web 

# Information

https://youtu.be/Aa_FAA3v22g

I will try to put the defaults by the https://tryhackme.com/room/puttingitalltogether thm room, now let us get started

### Load Balancers

When the traffic gets quite large, one webserver might will not be enough. The load balancer two main features are ensuring high traffic websites can handle the load and providing a failover if a server becomes unresponsive. It uses different algorithms to find the best server for the request, like **round-robin** which sends it to each server in turn, or **weighted**, which checks how many requests a server is currently dealing with and sends it to the least busy server. It can also perform periodic checks with each server to ensure they are running correctly, this is called **health check**. If a server stops to respond or slower, the load balancer will stop sending. Basically controls the packets so we will not have wait hours for a website, that might does not even up.![[829e340231cd8aa9f5ed2fa5c464ea80.svg]]

### CDN

A CDN (Content Delivery Networks) allows you to host static files from your website. If a website has many hosts, it will use the nearest to you, which is physically located and sends the request there instead of the other side of the world, basically controls it. Useful to host static files or speed up clients to visit a website

### WAF

A WAF (Web Application Firewall) sits between your web requests and web server, and protects the server from hacking or DOS attacks. Analyses the web request for common attack techniques and checks if you are a bot or you are not. It also limits the IPs and the requests per second against brute-force attacks.

# How Websites Work

A web server is a software that listens for incoming connections and utilises  the HTTP protocol to deliver web content to its clients. It delivers files from its root directory, which has definied, e.g. Nginx and Apache share the same default location of /var/www/html in Linux operating systems, and IIS uses C:\inetpub\wwwroot for the Windows operating systems.

### Virtual Hosts

It can host multiple websites with different domain names. These are basically text-based config files, and if a the hostnames requested HTTP header matches with the virtual hosts, the correct website will be provided.

#### Static Content

It never changes, cause it is **static**. Common examples are js, css and html. these are directly served from the webserver

#### Dynamic Content

It changes with the requests. For example, on a homepage of a blog, it will show you the latest entries. If a new entry has created, the home page it updated with it. Or if you search, the results will be different, depending on what word you search.

These changes what you end up is called **backend**, and everything you see in your browser is **frontend**. Some backend examples are php, python, ruby and nodejs. If index.php was built like this,

``` php
<html><body>Hello <?php echo $_GET["name"]; ?></body></html>`
```

It would output this to the client:

``` php
<html><body>Hello adam</body></html>
```

You could notice that the client does not see the php code, and it is because this code is backend.