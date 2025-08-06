### Challenge Name: [Euler's Totient]
---

### Description:
>Given N=p⋅q and two primes:  
p = 857504083339712752489993810777  
q = 1029224947942998075080348647219  
What is Euler's totient ϕ(N)?

---

### Solution:

#### 1. Understanding the Challenge:
- We are given two primes p and q and are asked to calculate Euler's totient of N i.e. ϕ(N).
- We know N = p.q
- We use the following two properties -
	1. If `a` and `b` are coprime, then
		`ϕ(a⋅b)=ϕ(a)⋅ϕ(b)`
		**Explanation:** Totient is multiplicative over coprime numbers.
	2. If `p` is a prime number, then
		`ϕ(p)=p−1`
      **Explanation:** All numbers less than a prime p are coprime to it.
- Hence ϕ(p.q) where both p and q are prime would be
	- ϕ(p.q) = ϕ(p).ϕ(q) = (p-1).(q-1)

#### 2. Step-by-Step Solution:
- 
```python
p = 857504083339712752489993810777
q = 1029224947942998075080348647219
phi = (p-1)*(q-1)
print(phi)
```