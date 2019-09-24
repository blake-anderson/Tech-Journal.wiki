FPING- Used to ping a number of hosts, and determine if they are up.

fping -g xxx.xxx.xxx.xxx/xx

NMAP- Used for network recon. Can scan through hosts using ICMP, TCP and UDP to check if hosts and ports are open. 

Basic Scan (Ping test, and TCP scan of 1000 most popular ports).
nmap xxx.xxx.xxx.xxx

NMap TCP Connect Scan- Can be helpful for finding open TCP ports. 
nmap -sT xxx.xxx.xxx.xxx

NMap FIN Scan-
nmap -sF xxx.xxx.xxx.xxx

NMap SYN Scan-
Nmap xxx.xxx.xxx.xxx -sS

Nmap- Run through a list of IP addresses.
nmap -iL list.txt

Pick a certain port in NMap-
Nmap xxx.xxx.xxx.xxx.xxx -p ####

Nmap OS Scan-
Nmap -O xxx.xxx.xxx.xxx
