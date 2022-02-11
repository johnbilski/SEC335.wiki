
**Network Scanning**
When scanning a network to look for its DNS a simple one-line command can be run to do this. This is assuming that it is a /24 network, however. The command is as follows - sudo nmap -Pn --open 1.2.3.4/8 -p 53 -oG outfile.txt. The -Pn parameter skips the host discovery aspect of the command, --open only shows open ports, and -oG makes the output greppable. 


**Reverse Lookup**
To perform a reverse lookup with nmap you will want to use the -sL parameter. An example of this command would be sudo nmap -sL 1.2.3.4/8 --dns-servers 1.2.3.9 | grep "". 


**Zone Transfer**
For a zone transfer you can see examples of this with a dig command that is shown in the lab sheet that is given. But as an example of what the command looks like is dig axfr @nsztml.digi.ninja zonetrasnsfer.me > zt.txt.