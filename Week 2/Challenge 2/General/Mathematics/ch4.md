### Challenge Name: [Modular Arithematic 2]
---

### Description:
>Now take the prime p=65537. Calculate 273246787654^(65536)mod 65537.  
  Do you need a calculator?
---

### Solution:

#### 1. Understanding the Challenge:
- We have been asked to calculate (a^p-1)mod p without using caclulator
- The idea lies in the famous Fermat's Little Therorem
- The theorem states that -
	- If `p` is a prime number and `a` is an integer not divisible by `p`, then:
     a^(p − 1) ≡ 1 mod p
     This means that raising `a` to the power `p − 1`, then taking modulo `p`, always gives 1.
  
#### 2. Step-by-Step Solution:
	The answer (flag) is 1.