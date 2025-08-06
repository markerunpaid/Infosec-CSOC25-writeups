### Challenge Name: [Modular Inverting]
---

### Description:
>What is the inverse element: 'd' such that 3⋅d ≡ 1 mod 13?

---

### Solution:

#### 1. Understanding the Challenge:
- We have been asked to calculate modular inverse of a number wrt some m
- Modular inverse of a number 'a' wrt to 'm' is s.t.
	a.(a^-1) mod m = 1
- We can use Fermat's little theorem to calculate modular inverse under specific conditions
	According to the theorem, if 'a' and 'p' are coprime (i.e., their greatest common divisor is 1), then:
	The modular inverse of 'a' modulo 'p' is given by:
	a ^ (p - 2) modulo p
	In other words:
	modular_inverse = a^(p - 2) mod p
	This works because Fermat's Little Theorem states that:
	**a^(p - 1) ≡ 1 mod p**
	and dividing both sides by 'a' gives:
	**a^(p - 2) ≡ a^(-1) mod p**
#### 2. Step-by-Step Solution:
	
```cpp
#include <bits/stdc++.h>
ll modpow(ll a, ll b, ll m)

{

    if (b == 0)

        return 1 % m;

    ll x = modpow(a, b / 2, m);

    x = (x * x) % m;

    if (b % 2 == 1)

        x = (x * a) % m;

    return x;

}

int main(){
	a = 3
	m = 13
	if(__gcd(a,m)==1)
	{
		cout<<modpow(a,m-2,m)<,endl;
	}
	return 0;
}
```