### Challenge Name: [JaWT Scrathpad]
---

### Description:
>Check the admin scratchpad! `https://jupiter.challenges.picoctf.org/problem/58210/` or http://jupiter.challenges.picoctf.org:58210

---

### Solution:

#### 1. Understanding the Challenge:
- The challenge asks us to login as an admin, which suggests that SQL injection or cookie manipulation might be involved.
#### 2. Tools Used:
- [ ] jwt encoder
- [ ] jwt decoder
- [ ] dev tools

#### 3. Step-by-Step Solution:
- The page asks us to login with any name other than admin
- I tried SQL injections but they don't work
- Also the page suggests to use a small name like 'John' which is suspicious and their is a hyperlink in John which leads us to John the Ripper's github repo, which clearly suggests there is some bruteforcing involved.
- Now I inspect the page and I see a jwt cookie, upon searching I found these are JSON Web Tokens and contain payload such as user and are signed with a secret key, we can edit them only if we know the secret key
- I dcode the cookie using official jwt website
- ![Pasted image 20250704212220](Pasted%20image%2020250704212220.png)
- Now the only thing we need is the secret key for that I will use John the Ripper
- ![Pasted image 20250704212538](Pasted%20image%2020250704212538.png)
- Yes we get the key - ilovepico
- Now I will modify the payload and change the user to 'admin', however the official website says the signature must be 256 bits or longer, so I use aclearnother website to encode the new cookie
- New cookie - `eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyIjoiYWRtaW4ifQ.gtqDl4jVDvNbEe_JYEZTN19Vx6X9NNZtRVbKPBkhO-s`
- I change the value of the cookie and reload the page
- Yes we logged in as the Admin and got the flag
- Flag - picoCTF{jawt_was_just_what_you_thought_44c752f5}