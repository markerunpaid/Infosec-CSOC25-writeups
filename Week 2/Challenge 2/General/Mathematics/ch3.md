### Challenge Name: [Modular Arithematic 1]
---

### Description:
>Calculate the following integers:  
11 ≡ x mod 6
8146798528947 ≡ y mod 17
The solution is the smaller of the two integers, (x,y), you obtained after reducing by the modulus.

---

### Solution:

#### 1. Understanding the Challenge:
- We have been asked to calculate modulus and print minimum of them
#### 2. Step-by-Step Solution:
	
```python
#include <bits/stdc++.h>
a = 11 % 6
b = 8146798528947 % 17
print(min(a, b)) #output : 4
```