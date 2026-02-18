# IRL

In a real-life scenario, we would be a lot more paranoid, and careful. here's my idea of an anonymous scan:

`sudo proxychains nmap -sS -T paranoid -f -O -Pn -D RND:50 --dns-servers 4.2.2.1,1.1.1.1 --data-length 36 -vvv --spoof-mac 00:03:93:AD:15:E5 -oN site.scan 178.237.222.51`

if the scan results gives back `filtered` ports, than that port is not it's original. In case of ftp, you should try a bounce attack, with `-b ftpserver`
