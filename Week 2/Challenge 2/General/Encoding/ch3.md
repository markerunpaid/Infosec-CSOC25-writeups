### Challenge Name: [Base64]
---

### Description:
>encoded = 72bca9b68fc16ac7beeb8f849dca1d8a783e8acf9679bf9269f7bf

---

### Solution:

#### 1. Understanding the Challenge:
- The source encoding is clearly hexadecimal
#### 2. Tools Used:
- [ ] Following python libraries - 
	- [ ] base64
	- [ ] bytes.fromhex

#### 3. Step-by-Step Solution:
	After decoding the hex text we recieve binary data which is again bas64 encoded
	We apply base64 decoding to retrieve the flag

```python
import base64

  
s = "72bca9b68fc16ac7beeb8f849dca1d8a783e8acf9679bf9269f7bf"

  
# Hex to binary (bytes)

bini = bytes.fromhex(s)

print(bini)

  
# Binary to base64

b64 = base64.b64encode(bini)

print(b64)
```