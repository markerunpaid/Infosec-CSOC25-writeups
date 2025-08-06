### Challenge Name: [Favourite byte]
---

### Description:
>I've hidden some data using XOR with a single byte, but that byte is a secret. Don't forget to decode from hex first.  
  73626960647f6b206821204f21254f7d694f7624662065622127234f726927756d

---

### Solution:

#### 1. Understanding the Challenge:
- We have been given a hexadecimal encoded string 
- Also the string is zored with some random number we don't know
- So we will have to bruteforce the key (number)

#### 2. Tools Used:
- [ ] Following python libraries - 
	- [ ] pwn (xor)
	- [ ] bytes.fromhex

#### 3. Step-by-Step Solution:
	- First we decode the hexadecimal encoded strings using bytes.fromhex
	- now we take xor of the string with all the integers from 1 to 255 i.e. every        possible 8 bit number and store the result as strings in a list (answers)
	- now we itereate through elements of answers and search for sustring -               'crypto{' if we find one we print it and break
	- We find that the flag was xored with the number 16
```python
from pwn import xor

byte_data = bytes.fromhex("73626960647f6b206821204f21254f7d694f7624662065622127234f726927756d")

print(byte_data)


answers = []

for i in range(256):

    ans = xor(byte_data,i)

    answers.append(str(ans))


for id,ans in enumerate(answers):

    if "crypto" in ans:

        print(f"{id} {ans}")

        break

print(FLAG.decode())```