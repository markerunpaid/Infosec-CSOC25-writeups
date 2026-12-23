### Challenge Name: [Client Side Again]
---

### Description:
>We have several pages hidden. Can you find the one with the flag?The website is running [here](http://saturn.picoctf.net:64043/).

---

### Solution:

#### 1. Understanding the Challenge:
- The hint folders folders folders suggest that we have to access deep urls
- The website looks like this
- ![Pasted image 20250703003602](Pasted%20image%2020250703003602.png)
-  It does not contain any clue

#### 2. Step-by-Step Solution:
	1.  Approach 1 - 
-  I inspect the page using dev tools
![Pasted image 20250703003845](Pasted%20image%2020250703003845.png)
- We notice that the image is requested from a different page which is /secret/assets
- So I go to /secrets/
- ![Pasted image 20250703004043](Pasted%20image%2020250703004043.png)
- Again the css file is requested from further /hidden/ , so I get there
- ![Pasted image 20250703004139](Pasted%20image%2020250703004139.png)
- As expected the login.css is again requested from /superhidden/ , as always I get to that page
- ![Pasted image 20250703004341](Pasted%20image%2020250703004341.png)
- Now the flag is colored white which we can see from the css and can easily chage to black
- Or we can directly copy it from the html
- The flag - `picoCTF{succ3ss_@h3n1c@10n_51b260fe}`



       2.  Approach 2 -
- We can using a linux tool namely FFUF (Fuzz faster u fool)
- With it we can automate the process of Directory Bruteforcing
- ![Pasted image 20250703005421](Pasted%20image%2020250703005421.png)
- -u flag is for url -w is for wordlist which I got from Github (it's a famous one Common.txt)
- As we can see it tried all 4750 possible directories and got 2 successful attempts
- We procced with secret as it seems suspicious
- ![Pasted image 20250703005805](Pasted%20image%2020250703005805.png)
- We again got hidden
- Beyond this the superhidden was not able to bruteforce
- However with little inspection we got an initiator of the login.css which was superhidden from where we could proceed as earlier