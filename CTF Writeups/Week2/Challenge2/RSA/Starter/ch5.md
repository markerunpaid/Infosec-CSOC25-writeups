### Challenge Name: [RSA Decryption]
---

### Description:
>I've encrypted a secret number for your eyes only using your public key parameters:
N = 882564595536224140639625987659416029426239230804614613279163
e = 65537
Use the private key that you found for these parameters in the previous challenge to decrypt this ciphertext:
c = 77578995801157823671636298847186723593814843845525223303932

---

### Solution:

#### 1. Understanding the Challenge:
- We are given `N`, `e` and ciphertext `c` and are asked to use the private key which we got in the previous challenge to decrypt the ciphertext
- The decryption of ciphertext in RSA is similar to the encryption
- `M = C^d mod N` , where `d = e^-1 mod phi(N)`

#### 2. Step-by-Step Solution:
```python
from pwn import xor

private_key = 121832886702415731577073962957377780195510499965398469843281  #from previous challenge

c = 77578995801157823671636298847186723593814843845525223303932

n = 882564595536224140639625987659416029426239230804614613279163

m = pow(c,private_key,n)

print(m)     #output: 13371337
```