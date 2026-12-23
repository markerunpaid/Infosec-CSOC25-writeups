### Challenge Name: [Java Script Kiddie 2]
---

### Description:
>We have been given that problem involves js only.

---

### Solution:

#### 1. Understanding the Challenge:
- We have to carefully inspect the source code of the page.

#### 2. Tools Used
- Python libraries -
	- PIL (Image)
#### 2. Step-by-Step Solution:
- I read the script and everything is similar to the first challenge except the value used for rotating columns
- `shifter = Number(key.slice((i*2),(i*2)+1))`
- This time the key is 32 digits long and we are picking only even indices digits making essentially the same 16 digit long key
```
9b    82    93    f4    af    43    0     0     d9    5c    1f    2a    ae    9     0     4e    
f5    50    bf    24    f9    57    1a    a     f3    34    49    34    42    44    44    3f
af    0     8e    79    3a    b7    1     72    0     d7    0     13    ff    0     5f    7f
33    0     0     df    e5    2a    44    41    0     0     0     6a    4e    48    8a    42
d8    10    4e    3f    ce    7f    2f    db    0     2c    0     70    0     c0    c2    0
ef    37    1     c7    74    3b    4     d4    1     ce    9c    91    49    4d    96    52
a0    49    0     f3    0     dc    85    ea    54    0     f8    45    0     cd    51    6c
60    26    46    26    d     0     ef    c2    90    0     8b    0     9a    ee    79    db
89    7f    90    0     0     a     ac    7     4b    0     d9    d     d2    41    63    1c
0     7f    66    47    89    0     e6    3b    85    0     e7    0     8b    de    1a    e5
a4    3     de    72    45    49    fc    47    c1    78    60    ed    f1    eb    1e    bf
40    f9    8d    2     e2    2     55    cd    18    3     44    28    77    0     86    e7
29    46    a2    5f    c6    3     fd    27    49    43    7e    2f    6     2e    d8    fd
90    6d    8d    8e    c6    23    9f    ac    eb    6c    b6    6f    2d    3f    d     98
5d    88    b3    88    72    2f    c2    e0    ac    79    7e    9d    3e    fa    b2    ca
9d    ce    d6    73    e7    5a    ac    14    eb    cf    7f    76    e7    e0    ba    97
af    39    81    b7    49    37    e3    fc    c7    d2    be    36    de    4     a     42
4d    97    38    1e    9e    8f    71    ec    24    71    b2    63    6b    16    dc    2
6c    4a    bf    24    9     b2    d5    10    cc    7d    f6    1e    7a    87    7b    37
a6    fc    97    bb    33    d2    78    6     46    71    71    5b    d7    9e    3f    9
77    25    9b    43    c6    d     89    f7    e7    f9    c9    e3    bb    d     25    12
22    b6    f5    70    1f    4b    df    d1    a4    eb    30    c3    5b    cf    4e    fc
fd    ff    9f    9b    cf    cd    1a    a2    c2    34    f9    6f    24    e3    3e    d3
80    ea    3b    89    38    d5    96    e7    a6    7c    68    df    1a    f4    6a    10
8c    35    98    cf    b0    5b    9d    fd    4e    e9    36    7e    f1    a0    9     a1
74    1d    ca    89    f5    7e    41    3c    9     ec    cc    9d    45    6e    1e    f5
ef    e2    39    87    97    df    6b    52    3e    4     ef    b7    30    4e    5     c2
cc    e2    92    4f    a9    c5    7e    5b    d7    df    a5    37    c9    ae    2e    44
21    52    33    8f    1e    e4    e3    f3    49    82    ba    f     f9    7e    4c    eb    
3b    d7    57    d9    9c    5a    eb    e7    ee    60    e7    81    7a    4     df    e7
dc    90    d7    29    72    df    ed    fe    be    7c    78    f3    65    cc    d5    34
37    5e    e     7a    97    11    58    17    91    f3    ac    81    72    e6    ce    37
43    5a    97    94    95    9b    36    a1    e3    3     7e    67    5e    73    7b    43
37    b1    16    8f    e9    46    a4    7e    7b    8f    aa    ef    b5    d7    1e    62
9     8f    6b    f5    2b    71    6b    ea    3b    c6    6a    90    7f    fe    df    4c
49    5d    f2    67    52    d0    cb    63    21    f9    b5    92    f9    fb    17    ba
6c    3f    6f    d2    ae    c2    36    c6    cc    f2    f6    7d    e4    7f    f2    3c
d0    c4    87    84    34    4e    ee    54    3b    4c    5e    e9    72    ff    c2    8d
28    d5    6f    ef    90    83    48    e8    31    f6    f6    df    24    63    df    9f
3f    69    79    7d    a5    1d    fb    a9    e3    24    c9    bb    3b    ff    5a    fe
7e    76    6a    ef    a5    4a    f1    41    99    ba    77    fa    d8    a0    2a    4b
47    3     eb    ad    40    55    bf    9a    e5    e7    10    3d    f3    ee    ab    87
2c    e7    7f    95    e3    6c    b3    3f    65    f2    80    f5    f     aa    ae    f9
be    4e    a7    48    5c    a5    ef    bc    2a    79    8d    fd    b2    4d    6e    d7
7f    53    bf    3f    49    12    0     0     6f    4e    4d    e3    94    3c    ae    7f
```
- The bytes array is as follows, this time to I guess the key based on the first 16 bytes of a PNG header and IHDR value
- The only problem this time was there were many possible keys (45) and we are not lucky enough to get the first key as answer
- So I used some python knowledge I first put all the possible keys into a 2d matrix and then used a try and except block, where if the image loading using PIL Image failed then I continue else I show the image
- In this way I got the qr, scanned it and got the flag
```python
#got the bytes array which is requested

import numpy as np

from PIL import Image

byte_arr = r'155 130 147 244 175 67 0 0 217 92 31 42 174 9 0 78 245 80 191 36 249 87 26 10 243 52 73 52 66 68 68 63 175 0 142 121 58 183 1 114 0 215 0 19 255 0 95 127 51 0 0 223 229 42 68 65 0 0 0 106 78 72 138 66 216 16 78 63 206 127 47 219 0 44 0 112 0 192 194 0 239 55 1 199 116 59 4 212 1 206 156 145 73 77 150 82 160 73 0 243 0 220 133 234 84 0 248 69 0 205 81 108 96 38 70 38 13 0 239 194 144 0 139 0 154 238 121 219 137 127 144 0 0 10 172 7 75 0 217 13 210 65 99 28 0 127 102 71 137 0 230 59 133 0 231 0 139 222 26 229 164 3 222 114 69 73 252 71 193 120 96 237 241 235 30 191 64 249 141 2 226 2 85 205 24 3 68 40 119 0 134 231 41 70 162 95 198 3 253 39 73 67 126 47 6 46 216 253 144 109 141 142 198 35 159 172 235 108 182 111 45 63 13 152 93 136 179 136 114 47 194 224 172 121 126 157 62 250 178 202 157 206 214 115 231 90 172 20 235 207 127 118 231 224 186 151 175 57 129 183 73 55 227 252 199 210 190 54 222 4 10 66 77 151 56 30 158 143 113 236 36 113 178 99 107 22 220 2 108 74 191 36 9 178 213 16 204 125 246 30 122 135 123 55 166 252 151 187 51 210 120 6 70 113 113 91 215 158 63 9 119 37 155 67 198 13 137 247 231 249 201 227 187 13 37 18 34 182 245 112 31 75 223 209 164 235 48 195 91 207 78 252 253 255 159 155 207 205 26 162 194 52 249 111 36 227 62 211 128 234 59 137 56 213 150 231 166 124 104 223 26 244 106 16 140 53 152 207 176 91 157 253 78 233 54 126 241 160 9 161 116 29 202 137 245 126 65 60 9 236 204 157 69 110 30 245 239 226 57 135 151 223 107 82 62 4 239 183 48 78 5 194 204 226 146 79 169 197 126 91 215 223 165 55 201 174 46 68 33 82 51 143 30 228 227 243 73 130 186 15 249 126 76 235 59 215 87 217 156 90 235 231 238 96 231 129 122 4 223 231 220 144 215 41 114 223 237 254 190 124 120 243 101 204 213 52 55 94 14 122 151 17 88 23 145 243 172 129 114 230 206 55 67 90 151 148 149 155 54 161 227 3 126 103 94 115 123 67 55 177 22 143 233 70 164 126 123 143 170 239 181 215 30 98 9 143 107 245 43 113 107 234 59 198 106 144 127 254 223 76 73 93 242 103 82 208 203 99 33 249 181 146 249 251 23 186 108 63 111 210 174 194 54 198 204 242 246 125 228 127 242 60 208 196 135 132 52 78 238 84 59 76 94 233 114 255 194 141 40 213 111 239 144 131 72 232 49 246 246 223 36 99 223 159 63 105 121 125 165 29 251 169 227 36 201 187 59 255 90 254 126 118 106 239 165 74 241 65 153 186 119 250 216 160 42 75 71 3 235 173 64 85 191 154 229 231 16 61 243 238 171 135 44 231 127 149 227 108 179 63 101 242 128 245 15 170 174 249 190 78 167 72 92 165 239 188 42 121 141 253 178 77 110 215 127 83 191 63 73 18 0 0 111 78 77 227 148 60 174 127'

  

byte_arr = list(map(int,byte_arr.split()))

  

#converting to hex

  

for i in range(len(byte_arr)):

    byte_arr[i] = hex(byte_arr[i])[2:]

  

# for row in range(int(len(byte_arr)/16)):

#     for col in range(16):

#         print(f'{byte_arr[16*row + col]:3}   ',end='')

#     print()

  

#valid PNG header in hex

png_header = r'89 50 4E 47 0D 0A 1A 0A 00 00 00 0D 49 48 44 52'

  

key = [0]*16

key[0] = 8

key[1] = 1

key[2] = 4

key[3] = 9

key[4] = 7

key[5] = 8

key[6] = 1

key[7] = 1

key[8] = 2  #2/3/4

key[9] = 9  #3/6/7/8/9

key[10] = 2 #2/3/4

key[11] = 8

key[12] = 5

key[13] = 3

key[14] = 1

key[15] = 5

keys = [

    [8, 1, 4, 9, 7, 8, 1, 1, 2, 3, 2, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 2, 3, 3, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 2, 3, 4, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 2, 6, 2, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 2, 6, 3, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 2, 6, 4, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 2, 7, 2, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 2, 7, 3, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 2, 7, 4, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 2, 8, 2, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 2, 8, 3, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 2, 8, 4, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 2, 9, 2, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 2, 9, 3, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 2, 9, 4, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 3, 3, 2, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 3, 3, 3, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 3, 3, 4, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 3, 6, 2, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 3, 6, 3, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 3, 6, 4, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 3, 7, 2, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 3, 7, 3, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 3, 7, 4, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 3, 8, 2, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 3, 8, 3, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 3, 8, 4, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 3, 9, 2, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 3, 9, 3, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 3, 9, 4, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 4, 3, 2, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 4, 3, 3, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 4, 3, 4, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 4, 6, 2, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 4, 6, 3, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 4, 6, 4, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 4, 7, 2, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 4, 7, 3, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 4, 7, 4, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 4, 8, 2, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 4, 8, 3, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 4, 8, 4, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 4, 9, 2, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 4, 9, 3, 8, 5, 3, 1, 5],

    [8, 1, 4, 9, 7, 8, 1, 1, 4, 9, 4, 8, 5, 3, 1, 5],

]

  

'''The script rotates each column based in the key value at that index so we just have to determine how much each column has to be rotated to make a valid png, which we can easily guess from the valid png header'''

  

for key in keys:

    result = byte_arr.copy()

  

    for i in range(16):

        shift = int(key[i])  # get digit at position i

        for j in range(len(byte_arr) // 16):

            result[j*16 + i] = byte_arr[((j + shift) * 16) % len(byte_arr) + i]

  
  

    for row in range(int(len(byte_arr)/16)):

        for col in range(16):

            print(f'{result[16*row + col]:3}   ',end='')

        print()

  

    #convert to bytes

    byte_data = bytes(int(h, 16) for h in result)

    print(byte_data)

  

    #convert to png

    with open("output.png", "wb") as f:

        f.write(byte_data)

    try:

        img = Image.open("output.png")

        img.show()

    except:

        continue
```
- ![Pasted image 20250706175542](Pasted%20image%2020250706175542.png)
- flag - picoCTF{14fb9aed341eac600d5322c198b64c87}