### Challenge Name: [XOR Starter]
---

### Description:
>Given the string `label`, XOR each character with the integer `13`. Convert these integers back to a string and submit the flag as `crypto{new_string}`.

---

### Solution:

#### 1. Understanding the Challenge:
- We have been given a string and we have to take xor of each character with a number form a new string and return it as a flag

#### 2. Tools Used:
- [ ] Following python libraries - 
	- [ ] pwn (xor)

#### 3. Step-by-Step Solution:
	1. Approach 1-
		- Manually convert each character to ascii
		- Take xor of ascii with 13 (given)
		- Conver back to character and append to answer (flag)

```python
#manual

string = "label"

xor each char with 13

ans = ""

for i in range(len(string)):

    num = ord(string[i])

    num = num^13

    ans += chr(num)

print(ans)
```
	  2.  Approach 2 -
		  - Use pwn library for the xor function
		  - It automatically implements the approach one
  
```python
#approach 2

#automatic

'''import pwn

string = "label"

ans = pwn.xor(string,13)    #yeah

print(ans.decode())'''
```