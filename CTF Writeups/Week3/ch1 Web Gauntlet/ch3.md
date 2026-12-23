### Challenge Name: [WEB Ganutlet 3]
---

### Description:
>Last time, I promise! Only 25 characters this time. Log in as admin Site: [http://mercury.picoctf.net:57802/](http://mercury.picoctf.net:57802/) Filter: [http://mercury.picoctf.net:57802/filter.php](http://mercury.picoctf.net:57802/filter.php)

---

### Solution:

#### 1. Understanding the Challenge:
- The challenge asks us to login as an admin, which suggests that SQL injection or cookie manipulation might be involved.

#### 2. Step-by-Step Solution:
- I just used the last challenge's payload and guess what.... It worked
- username - ad'||'min
- password - xyz' is not 'abc
- ![Pasted image 20250705184145](Pasted%20image%2020250705184145.png)
- ![Screenshot 2025-07-05 180955](Screenshot%202025-07-05%20180955.png)
- Flag - picoCTF{k3ep_1t_sh0rt_68847fdd50e1430d80990b518fac4edb}