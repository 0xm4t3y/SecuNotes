#web #enum 

# Information

Fuzz the oppertunities of the file types which the site allow from us to upload e.g. 

# Exploitation

First, you need to visit the exect location of the site, which allow us to upload the file e.g. asd.com/uploads/index.php. Then open it in burp, and send it to the indtruder. You have to add two lines, which contains (in case of php) these: 
Content-Disposition: form-data; name="file"; filename="shell§.php§"
Content-Type: application/x-php
Then select the payload, which should be a file that contains at least these words: 
- .php
- .php3
- .php4
- .php5
- .php6
- .php7
- .php8.1
- .php8.2
- .phtml
- .pht
- .php-s
- .phps

