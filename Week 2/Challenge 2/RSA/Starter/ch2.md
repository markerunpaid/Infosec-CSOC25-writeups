### Challenge Name: [Public Keys]
---

### Description:
>"Encrypt" the number 12 using the exponent e=65537 and the primes p=17 and q=23. What number do you get as the ciphertext?

---

### Solution:

#### 1. Understanding the Challenge:
- We are asked to encrypt a number in RSA fashion.
- For this we have been given the public key (n(p,q),e)
- The RSA encrypted message is - 
	- `C = M^e mod N`

#### 2. Step-by-Step Solution:
- We implement the encrypting function in cpp.
- `N = p*q`
- This relation is used to calculate the phi(N) which is further used to calculate the private key.
- It is the difficulty of factorizing N into two primes which makes RSA secure.

```cpp
#include <bits/stdc++.h>
typedef long long ll;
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
	ll m = 12, e = 65537, p = 17, q = 23;
	ll N = p*q;
	cout<<modpow(m,e,N);    //output: 301
	return 0;
}
```