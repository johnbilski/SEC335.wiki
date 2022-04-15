Target IP Address

The target ip address was found by using the command nslookup gloin.shire.local 10.0.5.22 


Open Ports

There were three open ports that were found, port 22, 443 and 3389 and the syntax for the command used to get these ports was sudo nmap --top-ports 100 -A 10.0.5.31 


Discovered Vulnerability

Due to the previous exercise this week I was able to determine that this site was vulnerable to SQLi. However when navigating to the site originally I was unable to figure out what to put in for reference code, then I tried seeing if there were any other sites that I could navigate to, and after a while, I was able to find an admin login page. The SQL I used to get into the admin side of the site was admin' OR '1' = 1'

How you achieved a foothold

Due to being able to access the admin side of things I was able to view the enrollees' page which allowed me to get the reference code to log in to the other login page and with research was able to find a way to use SQL to get the hash of the root password. The syntax to do this was https://10.0.5.31/entrance_exam/admin/view_enrollee.php?id=1'+UNION+SELECT+1,2,3,4,5,6,password,username,9,10,11,12,13,14,15+FROM+admin_list;


How you achieved root/Administrative level compromise

After getting the root password hash I used an online hash cracker “CrackStation” to get the password for root. In the image below you can see the cracked md5 password as well as what kind of hash it was. With this, I was able to ssh into the Gloin box. However, as this is a windows box the root username is Administrator, not root. So with this information I was able to ssh into the gloin box and cat the root flag and user flag files. 

How might the vulnerabilities be mitigated by the systems administrator and developer?

I believe that this could be mitigated by having input validation on the site to prevent sql attacks from occurring. 

Reflection
I honestly had a bit of trouble on this lab due to not using SQL previously, so it took me a while to gain access to the site and get admin privileges on the site to ssh into the box. 
