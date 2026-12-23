### Challenge Name: [Web Gauntlet 1]
---

### Description:
>Can you beat the filters? Log in as admin [http://jupiter.challenges.picoctf.org:19593/](http://jupiter.challenges.picoctf.org:19593/) [http://jupiter.challenges.picoctf.org:19593/filter.php](http://jupiter.challenges.picoctf.org:19593/filter.php)

---

### Solution:

#### 1. Understanding the Challenge:
- We are asked to login as admin, which suggest we should use sql injections, also we are given a filte.php url which tells us what keywords are filtered at each round.
#### 2. Tools Used:
- [ ] SQL injections

#### 3. Step-by-Step Solution:
- First I decided to read some resources on SQL injections, I read Github repo which was a collection of various payloads and then I read article from Portswigger which really helped in the challenge
- I got to know about different types of comments, line break tokens, string concatenation operator and also UNION which allows you to select multiple tables and returns all the sql responses appended to one another.
- ROUND 1 - 
	- php says 'or' is filtered so I tried commenting
	- username = admin' --
	- password = anything
	- Yes it worked
- ROUND 2 - 
	- php : or and like = --
	- Now I cannot use -- for comments but we have one more type of comments `/**/` these are multiline comments while the former were single line.
	- username = admin' /*
	- password = ok
	- It worked
- ROUND 3 -
	- php : or and = like > < --
	- Since /* is still not filtered I used the last input again but it didn't work this time, don't know why
	- So I use line break toke this time ;
	- It ends the current sql statement
	- username = admin';
	- password = anything
	- Yes! it worked
- ROUND 4 - 
	- php : or and = like > < -- admin
	- this time the term admin is filtered
	- So I try various methods mentioned on Port Swigger
	- username - AdmIN';
	- username - ADmin';
	- username - 0x61646d696e'; (hexadecimal of admin)
	- None of the above worked :-(
	- So now I use string concatenation method of ||
	- username - adm'||'in';
	- password - anything
	- YES! worked
- ROUND 5 - 
	- I try the last inputs again
	- username - adm'||'in';
	- password - anything
	- Yes! worked again!
	- ![Pasted image 20250705161718](Pasted%20image%2020250705161718.png)
- ![Pasted image 20250705161749](Pasted%20image%2020250705161749.png)
- Here is our flag
- Flag - picoCTF{y0u_m4d3_1t_cab35b843fdd6bd889f76566c6279114}