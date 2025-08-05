### Challenge Name: [Great snakes]
---

### Description:
Run the python file to get the flag (simple)

---

### Solution:

#### Step-by-Step Solution:
Run great_snakes.py file it prints the flag
It simply means the flag is first hex coded and then every second byte is xored with the preceding byte.

SOLUTION CODE-

```python
import sys

if sys.version_info.major == 2:

    print("You are running Python 2, which is no longer supported. Please update to Python 3.")

  
ords = [81, 64, 75, 66, 70, 93, 73, 72, 1, 92, 109, 2, 84, 109, 66, 75, 70, 90, 2, 92, 79]


print("Here is your flag:")

print("".join(chr(o ^ 0x32) for o in ords))
```
