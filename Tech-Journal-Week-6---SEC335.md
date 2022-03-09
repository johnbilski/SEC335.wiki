**How to Get Password Hashes**

The password hashes are stored in /etc/shadow, as root, you are able to cat that file so you can view the contents. 


**Format of the Shadow File**

![image](https://user-images.githubusercontent.com/98566106/157363333-308dff32-3863-4870-a96a-6734b4ae0152.png)
1. Username: It is your login name.

2. Password: It is your encrypted password. The password should be minimum of 8-12 characters long including special characters, digits, lower case alphabetic, and more. Usually, the password format is set to $id$salt$hashed, The $id is the algorithm used On GNU/Linux as follows:
     $1$ is MD5
     $2a$ is Blowfish
     $2y$ is Blowfish
     $5$ is SHA-256
     $6$ is SHA-512

3. Last password change (last changed): Days since Jan 1, 1970, that password was last changed

4. Minimum: The minimum number of days required between password changes i.e. the number of days left before the user is allowed to change his/her password

5. Maximum: The maximum number of days the password is valid (after that user is forced to change his/her password)

6. Warn: The number of days before the password is to expire that user is warned that his/her password must be changed

7. Inactive: The number of days after the password expires that account is disabled

8. Expire: days since Jan 1, 1970, that account is disabled i.e. an absolute date specifying when the login may no longer be used.

**How to Unshadow the Passwords**

Unshadow allows you to combine the contents of the /etc/shadow file with the contents of the /etc/passwd file so that you can crack the passwords. To do this the syntax for the command would be unshadow /etc/passwd /etc/shadow.

**John The Ripper**

Using the unshadow file that was created from the unshadow command, run the command sudo john unshadowfile. Within this command you can specify a wordlist and if you do not it will use the default John the Ripper wordlist. 

**Hashcat**

Hashcat is another cracking tool that was used over the course of this lab. An example of a hashcat command is hashcat -m 1800 -a 0 -o outputfile unshadowfile. The -m in the command is the hash type, the -a is attack mode and the -o is the file the recovered hash is outputted to. 

**Reflection**

When I first started this lab it took me a little bit to understand exactly what I was doing for this. But over the course of the lab I did research on my end as well as using the commands I was able to learn about why the contents of this lab are important as well as why it is good information to know. The initial things I had trouble with were running john the ripper and hashcat as I have never used them before so learning them was fun to do as it was a new tool that I can use in the future. Other than the initial challenge in learning the syntax I did not really have much trouble doing this lab thankfully, the only thing that took me ages was running john the ripper and hashcat against the rockyou.txt file we had. This lab also showed me how much harder it would be to find a random string of letters and numbers other than a word that has special characters.
