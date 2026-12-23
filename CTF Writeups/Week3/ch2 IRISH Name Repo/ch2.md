### Challenge Name: [### Irish-Name-Repo 2]
---

### Description:
>There is a website running at `https://jupiter.challenges.picoctf.org/problem/53751/` ([link](https://jupiter.challenges.picoctf.org/problem/53751/)). Someone has bypassed the login before, and now it's being strengthened. Try to see if you can still login! or http://jupiter.challenges.picoctf.org:53751

---

### Solution:

#### 1. Understanding the Challenge:
- We are asked if we can log into the given website but this time there is some sort of filtering

#### 2. Tools Used:
- [ ] Basic SQL injection

#### 3. Step-by-Step Solution:
- The website looks like follows
- ![Pasted image 20250703144923](../Pasted%20image%2020250703144923.png)
- The login page is simple and asks for the username and password
- ![Pasted image 20250703145112](../Pasted%20image%2020250703145112.png)
- I change the value from 0 (usually false) to 1 (true) as we did earlier
- And now the website start showing the SQL query after the login attempt, which is indeed very useful for injections.
- ![Pasted image 20250703145408](../Pasted%20image%2020250703145408.png)
- Now we will try basic SQL injections
- Username = admin' OR 1=1 --
	- the two hyphens at the end turn the following part into a comment which is password
- Password - OK (anything doesn't matters because commented)
- ![Pasted image 20250703153639](../Pasted%20image%2020250703153639.png)
- This time the SQL is detected, I am guessing it's because of the OR we use
- So we try another famous injection 
- Username - admin' --
- Password - (anything)
- ![Pasted image 20250703153754](../Pasted%20image%2020250703153754.png)
- Yes! this worked and we were right the website was filtering some SQL injections
- There is a whole list of famous injections available on this repo-
	- https://github.com/payloadbox/sql-injection-payload-list
- We got the flag - picoCTF{m0R3_SQL_plz_c34df170}