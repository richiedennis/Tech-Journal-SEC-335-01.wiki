## Bash
* Ping ip's in the range of 10.0.5.2 - 10.0.5.50 and outputs the list of ip addresses to sweep.txt
```bash
for i in $(seq 2 50); do ping 10.0.5.$i -c1 & done | grep -o "from 10.0.5.*" | grep -Eo '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' > sweep.txt
```
* Fping ip's in the range of 10.0.5.2 - 10.0.5.50 and outputs the list of ip addresses to sweep.txt
```bash
fping -g -a -q 10.0.5.0/24 > sweep.txt
```
* Conducts an nmap -sn scan of 10.0.5.2-50 and outputs the list of ip addresses to sweep.txt
```bash
sudo nmap -sn 10.0.5.2-50 | grep -o "10.0.5.*" > sweep.txt
```
* Portscanner script
```bash
hostfile=$1
portfile=$2
echo "host,port"
for host in $(cat $hostfile); do
        for port in $(cat $portfile); do
                timeout .1 bash -c "echo >/dev/tcp/$host/$port" 2>/dev/null &&
                        echo "$host,$port"
        done
done
```
## Reflection
Deliverable 10. Tech Journal - Reflections on this Module within a dated entry in your technical journal.  Provide link(s) to this content
