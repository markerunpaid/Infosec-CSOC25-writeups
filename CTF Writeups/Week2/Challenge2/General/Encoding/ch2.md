### Challenge Name: [Hex]
---

### Description:
>hex_data= 63727970746f7b596f755f77696c6c5f62655f776f726b696e675f776974685f6865785f737472696e67735f615f6c6f747d

---

### Solution:

#### 1. Understanding the Challenge:
- We have to convert the hex data to bytes
- 

#### 2. Tools Used:
- [ ] Following python tools - 
	- [ ] bytes.fromhex()
	
#### 3. Step-by-Step Solution:
```python
hex_data = r'63727970746f7b596f755f77696c6c5f62655f776f726b696e675f776974685f6865785f737472696e67735f615f6c6f747d'

print(bytes.fromhex(hex_data).decode())
```