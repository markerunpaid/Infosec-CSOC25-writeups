### Challenge Name: [You either know, XOR you don't]
---

### Description:
>0e0b213f26041e480b26217f27342e175d0e070a3c5b103e2526217f27342e175d0e077e263451150104

---

### Solution:

#### 1. Understanding the Challenge:
- We have been given a hexadecimal encoded string 
- We know that the string is xored with something (bytes)
- We use the property of xor -->
	- suppose our message is 'm', key is 'k' and cipher is 'c'
	- then --> c = m^ k
	- also --> c^k = m (m^k^k=c)
- We have c, but we know that m starts with 'crypto{'
- So we will use the first 7 bytes of 'm' and xor it with first 7 bytes of 'c', from this we will get the first seven bytes of the key 'k'

#### 2. Tools Used:
- [ ] Following python libraries - 
	- [ ] pwn (xor)
	- [ ] bytes.fromhex

#### 3. Step-by-Step Solution:
	- First we decode the hexadecimal encoded strings using bytes.fromhex
	- cipher_start = byte_data[:7] #first seven bytes of 'c'
	- known_plain = b"crypto{"   #first seven bytes of 'm'
	- we xor the above two and get the result as 'myXORke'
	- From this we can guess that key might be 'myXORkey'
	- Since the key is much shorter than the message is is appended again and again       to match the lenght of the message
	- We don't have to do this mannualy the xor (from pwn) will take care of this
	- Upon taking xor of 'c' with 'myXORkey' we retrieve the flag
```python
from pwn import xor

byte_data = bytes.fromhex("0e0b213f26041e480b26217f27342e175d0e070a3c5b103e2526217f27342e175d0e077e263451150104")

# print(byte_data)


cipher_start = byte_data[:7] 

known_plain = b"crypto{"

partial_key = xor(cipher_start, known_plain)

print(partial_key)  # b'myXORke'

  

#guess the key might be myXORkey

print(xor(byte_data, b'myXORkey'))  #yessss indeed it is!!!

print(FLAG.decode())
```