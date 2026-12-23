### Challenge Name: [Salty]
---

### Description:
>Smallest exponent should be fastest, right?  
**Challenge files:**  
  - [salty.py](https://cryptohack.org/static/challenges/salty_9854bdcadc3f8b8f58008a24d392c1bf.py)  
  - [output.txt](https://cryptohack.org/static/challenges/output_95f558e889cc66920c24a961f1fb8181.txt)
---

### Solution:

#### 1. Understanding the Challenge:
- We are given two files with the following content
- ![Pasted image 20250703020745](Pasted%20image%2020250703020745.png)
- On analyzing salty.py we get since the exponent `e` is  `1` no matter what `N` be the private key `d` will always be `1`
- This is because modular inverse of `1` w.r.t to any number >1 is always one
- Now since `d==1` , the encryption would fail, this is because
- `C = M mod N` and `M = C mod N` `(d==1)`
#### 2. Tools Used:
- [ ] Following python libraries - 
	- [ ] Crypto

#### 3. Step-by-Step Solution:
- First we decrypt the data by the method stated above
- Now we convert the long long to bytes and retrieve out flag.
- The flag is - `crypto{saltstack_fell_for_this!}`
```python
from Crypto.Util.number import long_to_bytes
d = 1

n = 110581795715958566206600392161360212579669637391437097703685154237017351570464767725324182051199901920318211290404777259728923614917211291562555864753005179326101890427669819834642007924406862482343614488768256951616086287044725034412802176312273081322195866046098595306261781788276570920467840172004530873767  

ct = 44981230718212183604274785925793145442655465025264554046028251311164494127485

  
# d = 1 mod phi(n) i.e. d = 1

m = pow(ct,d,n)

print(m)    #infact m==c becasue e = 1 ==> d = 1

byte_data = long_to_bytes(m)

print(byte_data.decode())    #output: crypto{saltstack_fell_for_this!}
```