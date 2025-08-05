### Challenge Name: [Resisting Bruteforce]
---

### Description:
>What is the name for the best single-key attack against AES?

---

### Solution:

#### 1. Understanding the Challenge:
- We have been asked the best single key attack against AES
- The attack is already mentioned in the prompt.
#### 2. Step-by-Step Solution:
- The attack is - biclique
- The biclique attack is a cryptanalysis technique used to slightly reduce the time complexity of brute-force key recovery attacks on block ciphers like AES.
  It works by constructing a **biclique structure** a type of mathematical relationship between partial encryptions and decryptions—that allows some steps to be reused across multiple key guesses.
  For AES-128, the biclique attack reduces the effective complexity from **2^128** to about **2^126.1**, which is only a small improvement and still not practical. However, it's notable because it's the first known attack to slightly beat brute-force on full-round AES.
- Flag - crypto{biclique}