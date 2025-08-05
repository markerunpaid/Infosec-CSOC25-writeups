### Challenge Name: [Structure of AES]
---

### Description:
>Included is a `bytes2matrix` function for converting our initial plaintext block into a state matrix. Write a `matrix2bytes` function to turn that matrix back into bytes, and submit the resulting plaintext as the flag.  
**Challenge files:**  
  - [matrix.py](https://cryptohack.org/static/challenges/matrix_e1b463dddbee6d17959618cf370ff1a5.py)

---

### Solution:

#### 1. Understanding the Challenge:
- We have been bytes2matrix function and asked to complete the matrix2bytes function
- The bytes2matrix function takes four bytes at a time form a 16 bytes long message and put them in a row, it does this step 4 times, which results in a `4*4` matrix 
- We have to convert this matrix back to the message
#### 2. Step-by-Step Solution:
- We return a list of characters which are traversed in the matrix.
- The flag is - crypto{inmatrix}
```python
def bytes2matrix(text):

    """ Converts a 16-byte array into a 4x4 matrix.  """

    return [list(text[i:i+4]) for i in range(0, len(text), 4)]

  

def matrix2bytes(matrix):

    """ Converts a 4x4 matrix into a 16-byte array.  """

    return [matrix[i][j] for i in range(4) for j in range(4)]

  

matrix = [

    [99, 114, 121, 112],

    [116, 111, 123, 105],

    [110, 109, 97, 116],

    [114, 105, 120, 125],

]

  

array = matrix2bytes(matrix)

  

for num in array:

    print(chr(num),end='')    #output crypto{inmatrix}
```