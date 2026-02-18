#linux 

# Set a grub password

We have to run `grub2-mkpasswd-pbkdf2` and set a password. This will give back us a hash, which we should put into its file (giyf)

# Partitioning and Encyption

Encripting a partiton means that it makes the filesystem unreadable without the decription key, which would be our password in this case.  In case of linux filesystems, in most cases, we want to use LUSK (Linux Unified Key Setup). its layout looks like 
![[Pasted image 20231024021248.png]]

- LUSK phdr: sdands for _LUKS Partition Header_. It stores information about the UUID, cipjer mode, key length and the checksum of the master key
- KM: _madj megfejti akinek 2 anyja van_
- Bulk Data: data of the encrypted master key

The pseudocode to encrypt is `enc_data = encrypt(cipher_name, cipher_mode, key, original, original_length)`. We would set the key via `key = PBKDF2(password, salt, iteration_count, derived_key_length)` and the set the method to decrypt the data, it would be `original = decrypt(cipher_name, cipher_mode, key, enc_data, original_length)`.
Install the package **cryptosetup-luks**, and chose the partition via `sudo fdsik -l`.  

## Encryption Steps

1. Set the partition for LUKS: `cryptsetup -y -v luksFormat /dev/sdb1`
2. Create a mapping: `cryptsetup luksOpen /dev/sdb1 EDCdrive`
3. Confirm 2nd step: ``ls -l /dev/mapper/EDCdrive` and `cryptsetup -v status EDCdrive``
4. Overwrite data with zero: `dd if=/dev/zero of=/dev/mapper/EDCdrive`
5. Format the partition: `mkfs.ext4 /dev/mapper/EDCdrive -L "Strategos USB"`
6. Mount it: mount /dev/mapper/EDCdrive /media/secure-USB

This would look like the following:
![[2023-10-24_02-48.png]]

# Firewalls

Basically a firewall filters the data which can be flown to the server or the client. There are two types of firewalls:

- **Host-based firewall:** it restricts packets to and from a single host, it has two main functions:
	Allow or deny packets from entering and leaving

- **Network-based firewall**: 
