### Challenge Name: [Extended GCD]
---

### Description:
>Using the two primes p=26513,q=32321, find the integers u,v such that  
p⋅u+q⋅v=gcd⁡(p,q)
Enter whichever of u and v is the lower number as the flag.

---

### Solution:

#### 1. Understanding the Challenge:
- We have been asked to implement the Extended Euclid's Algorithm and calculate the u and v of two numbers
- Recursion Logic -  
	- If a = 0, then:
		gcd = b`
        x =0, y = 1`  
        (Because `0·x + b·1 = b`)    
	- Otherwise, recursively compute:
    	gcd = gcd(b % a, a)
	    And from the recursive call, get coefficients `x1` and `y1` such that:  
    	(b % a)·x1 + a·y1 = gcd
	- Since `b % a = b - (b / a)·a`, substitute and rearrange:
		gcd = a·(y1 - (b / a)·x1) + b·x1
	- So the new coefficients are:
		- x = y1 - (b / a)·x1
		- y = x1
#### 2. Step-by-Step Solution:
	
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;  

ll gcd_extended(ll a, ll b, ll &x, ll &y)

{

    if (a == 0)

    {

        x = 0;

        y = 1;

        return b;

    }

    ll x1, y1;

    ll gcd = gcd_extended(b % a, a, x1, y1);

    x = y1 - (b / a) * x1;

    y = x1;

    return gcd;

}
int main()

{

    gcd_extended(26513,32321,x,y);

    cout<<min(x,y)<<endl;

    return 0;

}
```