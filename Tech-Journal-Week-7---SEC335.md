**Finding the IP Address**

At the start of the lab the first thing I did was nslookup for pippin.shire.local on the 10.0.5.22 network so that I could get the IP address of that box and then later in the lab break into the box. After using nslookup I was able to get the IP address of the pippin.shire.local box and was able to determine that the box's IP address was 10.0.5.25. 

**NMAP**

After getting the IP address I then had to figure out what ports were open on the 10.0.5.25 box, so to get the open ports I used nmap to figure those out. The nmap command that I used to figure out the open ports was sudo nmap -Pn -sV -A 10.0.5.25. The output of the command showed me that there were three ports that were open, FTP on port 21, ssh on port 22, and finally HTTP on port 80. An interesting thing that was seen on the FTP open port though was that anonymous login was an option to get into it. 

**FTP Server**

I did research on anonymous login for FTP and was able to determine that I could login with anonymous and the password can be either just hitting enter or typing in anonymous. From there I then gained access to the FTP server and was able to see the directories by using dir. As a task was to upload a file I then made a file called bilski.txt and used the put command to put it on the FTP server. Another thing that I was able to do was that I was able to get the local settings file onto my system by using get LocalSettings.php and I was able to get it to the desktop of my kali machine. I was also able to upload a PHP web shell to the FTP server as I had permission to upload files to the FTP server, so I got a simple web shell and placed the code in a PHP file and then navigated to that file through firefox and visiting that address. From there I copied the code of the simple web shell and pasted it into the address of the webpage and I Was able to cat the contents of /etc/passwd because of it. The URL with the script attached to it would look like HTTP://10.0.5.25/upload/bilski.php?cmd=cat+/etc/passwd which allowed me to get the contents of the passwd file. From there I checked the hint video as I was stuck on what to do for a while, and with that, I Was able to determine that there was a password in the localsettings.php file and with that, I was able to ssh into the 10.0.5.25 box. 

**SSH**

The reason that I went into the box with ssh was that within the localsettings.php file there MySQL database that I was also able to access, so due to that I then used ssh to get into the 10.0.5.25 box to try and extract the information that I needed. I then used the MySQL command MySQL -u root -p to gain access to the MySQL database. Then within there, I targeted the MediaWiki database, and then to get the user information that I wanted I used the command select user_name, user_password from user; so that I could see the username and the hashed password that was stored within that database. From there I copied out the Pippin hashed password. 

**Cracking the Password**

To crack the password I read the link that was provided to use and attempted to figure out the correct format for a while but I, unfortunately, could not figure it out on my own and had to ask a classmate for assistance. From there I took out the username of Pippin, which was in position 1, then the information in position two and five in the hash, I will not say what they are so I do not spoil the information. Then I ran hashcat to get the actual password, and thanks to the hint of a lord of the rings character whose name started with a lowercase s, I made a short wordlist from the data stored in the rockyou file after using grep to get the names and exported them to a shortwordlist.txt file that I could use as my wordlist with hashcat. The command that I used for this was hashcat -m 12100 pippin.txt -w 4 -a 0 shortwordlist.txt. From the output of hashcat I was able to get the root password for the peregrin.took account(I won't spoil it) and gained root access to the pippin.shire.local box. 


**Reflection**

The mistake that Pippin made in this FTP server was allowing the anonymous FTP user login. This allowed anyone who had access to the FTP server to log in without having an account for the FTP server. A way to remedy this issue so another person would not gain root access on this FTP server would be to disable anonymous login through FTP, as when someone is able to do that as shown by this lab, it is very likely that they can gain full control over a box due to that one misconfiguration. I did use the hint videos a little when I got stuck from where to go after getting the account name for pippin on the FTP server as well as requiring help to get the password in a format that could be used in hashcat. But I did also do quite a bit of research to figure out about FTP MySQL database commands as well as a few other things in the lab. 


