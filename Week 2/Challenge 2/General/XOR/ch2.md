### Challenge Name: [Xor Properties]
---

### Description:
>KEY1 = a6c8b6733c9b22de7bc0253266a3867df55acde8635e19c73313  
KEY2 ^ KEY1 = 37dcb292030faa90d07eec17e3b1c6d8daf94c35d4c9191a5e1e  
KEY2 ^ KEY3 = c1545756687e7573db23aa1c3452a098b71a7fbf0fddddde5fc1  
FLAG ^ KEY1 ^ KEY3 ^ KEY2 = 04ee9855208a2cd59091d04767ae47963170d1660df7f56f5faf

---

### Solution:

#### 1. Understanding the Challenge:
- We have been given a single key i.e. ke1 which and other keys zored with the key1
- All the keys are hexadecimal encoded

#### 2. Tools Used:
- [ ] Following python libraries - 
	- [ ] pwn (xor)
	- [ ] bytes.fromhex

#### 3. Step-by-Step Solution:
	- First we decode all the hexadecimal encoded strings using bytes.fromhex
	- Then we take xor of all the keys with the flag
	- Above step can be done all at once with the pwn library's xor function
```python
import pwn

key1 = "a6c8b6733c9b22de7bc0253266a3867df55acde8635e19c73313"

key2_xor_key1 = "37dcb292030faa90d07eec17e3b1c6d8daf94c35d4c9191a5e1e"

key2_xor_key3 = "c1545756687e7573db23aa1c3452a098b71a7fbf0fddddde5fc1"

FLAG_xor_key1_xor_key3_xor_key2 = "04ee9855208a2cd59091d04767ae47963170d1660df7f56f5faf"

  

#first lets's convert evrything to bytes from hex

key1 = bytes.fromhex(key1)

key2_xor_key1 = bytes.fromhex(key2_xor_key1)

key2_xor_key3 = bytes.fromhex(key2_xor_key3)

FLAG_xor_key1_xor_key3_xor_key2 = bytes.fromhex(FLAG_xor_key1_xor_key3_xor_key2)

key2 = pwn.xor(key1,key2_xor_key1)

key3 = pwn.xor(key2,key2_xor_key3)

  

FLAG = pwn.xor(FLAG_xor_key1_xor_key3_xor_key2,key1,key2,key3)

print(FLAG.decode())```