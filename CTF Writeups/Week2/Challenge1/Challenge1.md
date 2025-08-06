### Challenge Name: [challenge_1]
---

### Description:
>encoded -  01000011 01010011 01001111 01000011 00110010 00110101  173 61 144 63 156 67 61 146 171  49 110 103 95 100 49  66 66 33 72 33 6e 37 5f 33  bmMwZDFuZzV9

---

### Solution:

#### 1. Understanding the Challenge:
- There are 5 different encodings used in the encoded text, which is easily determined by extra spaces between each one of them
- Encodings are as follows - 
	- Binary
	- Octal
	- decimal
	- hexadecimal
	- base64

#### 2. Tools Used:
- [ ] Following python libraries - 
	- [ ] base64
	- [ ] Crypto.Util.number
	- [ ] pwn

#### 3. Step-by-Step Solution:

```python
import base64

from Crypto.Util.number import long_to_bytes

from pwn import xor

s = "01000011 01010011 01001111 01000011 00110010 00110101  173 61 144 63 156 67 61 146 171  49 110 103 95 100 49  66 66 33 72 33 6e 37 5f 33  bmMwZDFuZzV9"

  
#part one (simple binary to ascii)

bini = "01000011 01010011 01001111 01000011 00110010 00110101"

ans1 = ""

words = bini.split()

for w in words:

    ans1 += chr(int(w,2))

  
#part two (octal 1-8 too decimal (ascii))

integers = "173 61 144 63 156 67 61 146 171"

ans2 = ""

int_list = integers.split()

for i in range(len(int_list)):

    int_list[i] = int(int_list[i],8)

for num in int_list:

    ans2 += chr(num)

  
#part three (decimal as ascii)

ans3 = ""

numbers = "49 110 103 95 100 49"

lis = numbers.split()

num = list(map(int,lis))

for n in num:

    ans3 += chr(n)

  
#part four hexadecimal

hexx = "66 66 33 72 33 6e 37 5f 33"

byte_data = bytes.fromhex(hexx).decode()

ans4 = byte_data


#part five (base64)

encoded = "bmMwZDFuZzV9"

ans5 = (base64.b64decode(encoded)).decode()


print(ans1+ans2+ans3+ans4+ans5)
