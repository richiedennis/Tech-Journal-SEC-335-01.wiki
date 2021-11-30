## SSH Single Port Forwarding
* `ssh -N -L 9200:10.0.5.32:22 samwise@10.0.5.23`
* `ssh gandalf@127.0.0.1 -p 9200`
## SOCKS5 Proxy Configuration
1. Install FoxyProxy Basic
2. Head to the options Page and click add
3. Add a title and a local (127.0.0.1) IP address as well as a port (12345). Set the proxy type as SOCKS5. Save this and power it on.
4. Run the following command: `ssh -D 12345 -i aws/SEC335.pem ubuntu@ec2-3-89-65-111.compute-1.amazonaws.com`
