### Challenge Name: [Ascii]
---

### Description:
>[99, 114, 121, 112, 116, 111, 123, 65, 83, 67, 73, 73, 95, 112, 114, 49, 110, 116, 52, 98, 108, 51, 125]
>flag is simply character representation of each of the ascii values(7 bit)

---

### Solution:

#### 1. Understanding the Challenge:
- We just need to convert the integers(ascii values) to character to get the flag

#### 2. Step-by-Step Solution:
```python
num = [99, 114, 121, 112, 116, 111, 123, 65, 83, 67, 73, 73, 95, 112, 114, 49, 110, 116, 52, 98, 108, 51, 125]

print("The flag is: )
for n in num:
	print(chr(num),end='')
	
```