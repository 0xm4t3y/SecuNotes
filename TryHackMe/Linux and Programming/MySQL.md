#web #programming 
# Information

basically it is an online client-server database(RDMS = relational database management system) coded in sql,
[https://dev.mysql.com/doc/dev/mysql-server/latest/PAGE_SQL_EXECUTION.html](https://dev.mysql.com/doc/dev/mysql-server/latest/PAGE_SQL_EXECUTION.html)
[https://www.w3schools.com/php/php_mysql_intro.asp](https://www.w3schools.com/php/php_mysql_intro.asp)

# Exploitation

it the nmap scan gave a line seems like 'mysql_native_password', then the login datas would probably be root:password. you can test the credentials by trying to connect via "mysql -h <ip> -u <username> -p". if it works, or got the credentials, go to msfconsole and search for mysql_sql. set the required things, then cange the sql option to 'show databases'. it will give you a list of the users.
you can search for mysql_schemadump and run it, than mysql_hashdamp, which you can get the user from, and also its hash