### Challenge Name: [Greatest Common Divisor]
---

### Description:
>calculate gcd(a,b) for a=66528,b=52920

---

### Solution:

#### 1. Understanding the Challenge:
- We have been asked to implement the Euclid's Algorithm and calculate the gcd of two numbers
- It is based on the principle that:
	gcd(a, b) = gcd(b, a % b)**  
	(Repeat until `b = 0`, then `gcd = a`)

It efficiently reduces the problem using repeated modulo operations.

#### 2. Step-by-Step Solution:
	- We implement a reccursive function to compute the gcd using Euclid's Algorithm
	- The base case invovles
		if a==0 return b else return gcd(b%a,a)
	- Also we don't have to take care of which is larger (a or b) since the               remainder of a larger divisor is the dividend itself so after one call the          smaller would always be 'a' and the larger would be 'b'
	
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;  

ll gcd(ll a, ll b)

{

    if (a == 0)

        return b;

    return gcd(b % a, a);

}
int main()

{

    cout << gcd(66528, 52920) << endl; // Output: 1512

}
```