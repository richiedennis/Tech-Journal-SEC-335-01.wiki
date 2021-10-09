# Password Cracking
[Cracked Accounts Spreadsheet](https://docs.google.com/spreadsheets/d/1YsOcCvYTktrItJIbi586gNzZy0_Oln3klE9rIlwqciw/edit#gid=0)

The format of the shadow file:

Example: 
billy: $6$feahuiOBON$feaiophfo3i231/feaioh38hAFEWA!3uh/!@#DFjiohpoua:18900:0:99999:7 :::

In this case, the first field (billy) is the username. The algorithm can be determined by the first numerical value in the field. In this case, it is $6 which indicates SHA512. The salt is the field between the second and third dollar sign. The hash is the field following the third dollar sign. 

the use of unshadow: the unshadow command will combine the /etc/passwd and /etc/shadow to create 1 file with username and password details.

* [cracking with john](https://www.section.io/engineering-education/password-cracking-with-john-the-ripper/)
* [cracking with hashcat](https://cryptokait.com/2020/02/24/password-cracking-with-hashcat/)

# Reflection
Personally, I had a lot of difficulty cracking with john. I was getting an error, I am not sure if it was a syntax error or a problem with one of the files, but I spent the better part of 3 hours trying to figure out the solution to the error. So for me, because of this, I found John the Ripper not very user-friendly and the lab wasn't very enjoyable for me. I wish there was a bit more help with how to use John explained in the lab. However, I did learn about lot more about hashes and salts this week as well as how to interpret the /etc/shadow file. 