### Challenge Name: [Bytes and Big Integers]
---

### Description:
>encoded = 11515195063862318899931685488813747395775516287289682636499965282714637259206269

---

### Solution:

#### 1. Understanding the Challenge:
- Each character is converted to it's ascii and then to it's binary
- All the 4 bit binary is appended
- Each 8 bit (1 byte) is converted into hex

#### 2. Step-by-Step Solution:
	1. Approach 1-
		- Convert decimal to hex
		- Convert each hex i.e. two characters to decimal (ascii values)
		- Converting the ascii to characters

```python
dec = 11515195063862318899931685488813747395775516287289682636499965282714637259206269

#approach 1

#dec to hex

hexx = hex(dec)

#hex is appended hex of each ascii  (appended hex)

string = ""

i = 2

while i<len(hexx)-1:

    string += chr(int(hexx[i:i+2],16))  #back to decimal(ascii) from hex

    i+=2

print(string)
```
	  2.  Approach 2 -
		  - Convert decimal to binary
		  - Take eight bits convert to decimal
		  - Convert decimal to characters
  
```python
#approach 2

bini = bin(dec)[2:]

print(bini)

# Pad to nearest byte

if len(bini) % 8 != 0:

    bini = '0' * (8 - len(bini) % 8) + bini

ans = ""

i = 0

while i < len(bini):

    sub = int(bini[i:i+8], 2)

    ans += chr(sub)

    i += 8

print(ans)
```


	3. Approach 3 - 
		- Use the inbuilt Crypto library
		- long_to_bytes automatically implementes the second approach also we don't            have to manually take care of padding, it pads with required zeroes
		
```python
'''Uses the second approach and automatically takes care of padding and all'''

from Crypto.Util.number import long_to_bytes

# Convert decimal to bytes

byte_data = long_to_bytes(dec)

ascii_string = byte_data.decode()

print(byte_data)

print(ascii_string)
```