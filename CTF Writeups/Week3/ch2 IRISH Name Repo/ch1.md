### Challenge Name: [### Irish-Name-Repo 1]
---

### Description:
>There is a website running at `https://jupiter.challenges.picoctf.org/problem/39720/` ([link](https://jupiter.challenges.picoctf.org/problem/39720/)) or http://jupiter.challenges.picoctf.org:39720. Do you think you can log us in? Try to see if you can login!
---

### Solution:

#### 1. Understanding the Challenge:
- We are asked if we can log into the given website

#### 2. Tools Used:
- [ ] Basic SQL injection

#### 3. Step-by-Step Solution:
- The website looks like follows
- ![Pasted image 20250703144923](../Pasted%20image%2020250703144923.png)
- The login page is simple and asks for the username and password
- ![Pasted image 20250703145112](../Pasted%20image%2020250703145112.png)
- Upon inspection we spot a suspicious thing 
- ![Pasted image 20250703145208](../Pasted%20image%2020250703145208.png)
- I change the value from 0 (usually false) to 1 (true)
- And now the website start showing the SQL query after the login attempt, which is indeed very useful for injections.
- ![Pasted image 20250703145408](../Pasted%20image%2020250703145408.png)
- Now we will try basic SQL injections
- Username = Admin' OR 1 = 1 --
	- the two hyphens at the end turn the following part into a comment which is password
- Password - OK (anything doesn't matters because commented)
- ![Pasted image 20250703145619](../Pasted%20image%2020250703145619.png)
- We got the flag - picoCTF{s0m3_SQL_c218b685}