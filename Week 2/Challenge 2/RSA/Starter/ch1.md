### Challenge Name: [Modular Exponentiation]
---

### Description:
>To grab the flag, find the solution to 101^17 mod 22663

---

### Solution:

#### 1. Understanding the Challenge:
- We are asked to calculate a^b mod c
- The only problem is these evaluate to very large numbers causing overflow especially if we work in cpp
- So we use the concept of modular exponentiation where modulo is performed on each step which ensures the number always remains smaller than 'm'
- Also the steps are reduced to `log(b)` by halfing the power on each iteration

#### 2. Step-by-Step Solution:
- We implement the modpow fucn which calculates a^b mod m in log(b) time complexity.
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
	cout<<modpow(101,17,2263);
	return 0;
}
```