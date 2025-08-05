### Challenge Name: [challenge_2]
---

### Description:
>source.enc = d2l0aCBvcGVuKCdmbGFnLnR4dCcsICdyJykgYXMgZiA6DQogICAgZmxhZyA9IGYucmVhZCgpDQoNCnMgPSAnJy5qb2luKGZvcm1hdChvcmQoaSksICcwMngnKSBmb3IgaSBpbiBmbGFnKQ0KZSA9ICIiDQoNCmZvciBpIGluIHJhbmdlKDAsbGVuKHMpLDQpIDoNCiAgICBlICs9IGZvcm1hdChpbnQoc1tpOmkrMl0sMTYpLCAnMDJ4JykrZm9ybWF0KGludChzW2k6aSsyXSwxNileaW50KHNbaSsyOmkrNF0sMTYpLCAnMDJ4JykNCg0Kd2l0aCBvcGVuKCdvdXRwdXQudHh0JywgJ3cnKSBhcyBmIDoNCiAgICBmLndyaXRlKGUp=
>outpur.txt = 43104f0c32077b0230455f346e5e77285868722d345a643b6256350636027d77

---

### Solution:

#### 1. Understanding the Challenge:
- The source encoding is clearly base64 which can be seen by the '=' padding at the end
- output is the encoded flag
- Encodings are as follows - 
	- Base64
	- hexadecimal

#### 2. Tools Used:
- [ ] Following python libraries - 
	- [ ] base64
	- [ ] pwn (xor)

#### 3. Step-by-Step Solution:
Decoded source.enc was as follows - 
```python
with open('flag.txt', 'r') as f :
    flag = f.read()

s = ''.join(format(ord(i), '02x') for i in flag)
e = ""

for i in range(0,len(s),4) :
    e += format(int(s[i:i+2],16), '02x')+format(int(s[i:i+2],16)^int(s[i+2:i+4],16), '02x')

with open('output.txt', 'w') as f :
    f.write(e)
```

It simply means the flag is first hex coded and then every second byte is xored with the preceding byte.

SOLUTION CODE-

```python
from pwn import xor

import base64

source = r'd2l0aCBvcGVuKCdmbGFnLnR4dCcsICdyJykgYXMgZiA6DQogICAgZmxhZyA9IGYucmVhZCgpDQoNCnMgPSAnJy5qb2luKGZvcm1hdChvcmQoaSksICcwMngnKSBmb3IgaSBpbiBmbGFnKQ0KZSA9ICIiDQoNCmZvciBpIGluIHJhbmdlKDAsbGVuKHMpLDQpIDoNCiAgICBlICs9IGZvcm1hdChpbnQoc1tpOmkrMl0sMTYpLCAnMDJ4JykrZm9ybWF0KGludChzW2k6aSsyXSwxNileaW50KHNbaSsyOmkrNF0sMTYpLCAnMDJ4JykNCg0Kd2l0aCBvcGVuKCdvdXRwdXQudHh0JywgJ3cnKSBhcyBmIDoNCiAgICBmLndyaXRlKGUp'

hexx = r'43104f0c32077b0230455f346e5e77285868722d345a643b6256350636027d77'

source_decoded = base64.b64decode(source)

print(source_decoded.decode())

byte_data = bytearray.fromhex(hexx)  # mutable

print(byte_data)

i = 1

while i<len(byte_data)-1:

    byte_data[i] = xor(byte_data[i-1],byte_data[i])[0]

    i+=2

print(byte_data.decode())
```
