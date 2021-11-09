How to search for suid programs across a system:

`find / -perm -u=s -type f 2>/dev/null`

How to search for world writeable files in a directory:

`find /etc/ -maxdepth 1 -perm -o+w -type f`

### Note: if you don't put the -maxdepth field first, you will get an error