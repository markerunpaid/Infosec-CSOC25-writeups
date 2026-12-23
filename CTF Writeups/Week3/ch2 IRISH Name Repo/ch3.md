### Challenge Name: [### Irish-Name-Repo 3]
---

### Description:
>There is a secure website running at `https://jupiter.challenges.picoctf.org/problem/54253/` ([link](https://jupiter.challenges.picoctf.org/problem/54253/)) or http://jupiter.challenges.picoctf.org:54253. Try to see if you can login as admin!
---

### Solution:

#### 1. Understanding the Challenge:
- We are asked if we can log into the given website but this time there is a single field password and there is some sort of encryption.

#### 2. Tools Used:
- [ ] Basic SQL injection

#### 3. Step-by-Step Solution:
- The website looks like follows
- ![Pasted image 20250703144923](../Pasted%20image%2020250703144923.png)
- The login page is simple and asks for the password
- ![Pasted image 20250703154603](../Pasted%20image%2020250703154603.png)
- This time too I change the debug value from 0 (usually false) to 1 (true) as we did earlier.
- And now the website start showing the SQL query after the login attempt, which is indeed very useful for injections.
- Now we will try basic SQL injections
- Password = ' OR '1'='1
- ![Pasted image 20250703154820](../Pasted%20image%2020250703154820.png)
- What we notice is the numbers remains the same but the character 'OR' are substituted by 'BE'
- This suggests the password is probably using substitution cipher
- So in order to understand the full cipher i pass the following
- ![Pasted image 20250703155031](../Pasted%20image%2020250703155031.png)
- From here we can figure out what is replaced by what
- So in order to type "OR" we must send "BE"
- ![Pasted image 20250703155118](../Pasted%20image%2020250703155118.png)
- Yes we were right "BE" is interpreted as "OR" and our injection works
- We got the flag - picoCTF{3v3n_m0r3_SQL_7f5767f6}