### Challenge Name: [Intro to Burp]
---

### Description:
>Try [here](http://titan.picoctf.net:60009/) to find the flag

---

### Solution:

#### 1. Understanding the Challenge:
- The link leads us to a website, which asks us various credentials to log in, once we do it asks for otp which we don't have.

#### 2. Tools Used:
- [ ] Mod Header extension (chrome)

#### 3. Step-by-Step Solution:
- I inspected the request header and see various things
- I changed value of Content Length to 100, and the website did not load, which made me suspicious
- I changed it again to 0 and yes! we got the flag
- ![Pasted image 20250706004101](Pasted%20image%2020250706004101.png)
	- flag - picoCTF{#0TP_Bypvss_SuCc3$S_e1eb16ed}