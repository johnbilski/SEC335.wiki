**SUID **

The command that I used to get the SUID programs is 

**find / -perm -u=s -type f 2>/dev/null**


**Word Writeable Files**

The command I used to find the word writeable file is 

**find / -perm -o+w -type f 2>/dev/null**