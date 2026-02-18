
![[Pasted image 20241029095851.jpg]]


The HTTP Host Header is a mandatory field since `HTTP/1.1`, and it specifies the domain that the client wants to access!

In case a user wants to visit a URL like `https://www.youtube.com/watch?v=dQw4w9WgXcQ`, the request that contains the header, would look something like

```HTTP
GET /watch?v=dQw4w9WgXcQ HTTP/2 
Host: www.youtube.com
```

