
# Information

hashing is NOT an encrypt method, rather an encode one. it works by an algorithm and always stays the same. you can salt the hashes, so it will be pretty hard to guess the hash without the salt word. when you crack a hash, basically you hash the word in the same way as the encoded one, and it compiles the two hash, so when they matches, you find the correct hash.
# Single Crack Mode

there are not just only the brute force or wordlist attack options avalible to crack a hash, you can use the *--single* flag. by that, john will create a wordlist of variations of the username, like mike, mike1, Mike, MIke etc. if you want to crack a hash with this, you have to write the username behind the hash, so john will know what name it should write the wordlist about. e. g. mike:a1efee03adcdfsadeasd2f2e3

we can also set up custom rules in the /etc/john/john.conf file,

# Cracking SSH Key Passwords
okay read the following 2 and guess bitch :*

# Cracking Rar Protected file
using **rar2john** we can create a crackable file for john, with the following **unrar asd.rar > asd.john** 
we can then crack the value with john, for example **john --wordlist=/usr/share/wordlists/rockyou.txt asd.john**
# Cracking Zip Protected File
we can still use john, but first with the program **zip2john**
we are going to create a crackable file for john. for example
**zip2john protected.zip > zip.john**
then we can crack it with a simple john command
e.g. **john --wordlist=/usr/share/wordlists/rockyou.txt zip.john**
# Cracking Linux Hash


john (to crack with cpu) and hashcat (to crack with gpu) are the most common and tough tools avalible for hash cracking. for example, to crack a linux hash, you need to unshadow the file
>unshadow <path to passwd> <path to shawod> > unshadowed.txt
both of the files requires root privileges, and can be found in in the /etc/ directory.  rGgL]sIM!>jD90[e