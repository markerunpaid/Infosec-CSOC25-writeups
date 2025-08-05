### Challenge Name: [Private Keys]
---

### Description:
>Given N=p⋅q and two primes:  
p = 857504083339712752489993810777  
q = 1029224947942998075080348647219  
and the exponent e=65537, what is the private key d≡e−1 mod ϕ(N)?

---

### Solution:

#### 1. Understanding the Challenge:
- We are given two primes p and q and the exponent e and are asked to calculate the private key
- The private key `d` is nothing but the modular inverse of `e` wrt `ϕ(N)`

#### 2. Tools Used:
- [ ] Following python libraries - 
	- [ ] Crypto.Util.number

#### 3. Step-by-Step Solution:
-  I use Crypto library which has already implemented inverse function
- Although the same could be achieved through python's pow() function
```python
from Crypto.Util.number import inverse

p = 857504083339712752489993810777

q = 1029224947942998075080348647219

e = 65537

phi = (p - 1) * (q - 1)

d = inverse(e, phi)

print(d)
```