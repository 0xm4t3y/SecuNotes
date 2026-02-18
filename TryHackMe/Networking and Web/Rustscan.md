#web #enum 
# Information

faster nmap alternative
--top flag for the 1000 default ports
-a to set the ip
--ulimit 5000 to not fuck the host 
-- to the end for nmap flags and usage
e.g. 
**rustscan -a 10.10.196.223 --ulimit 5000 --top -- -A -sS -oN results.txt**