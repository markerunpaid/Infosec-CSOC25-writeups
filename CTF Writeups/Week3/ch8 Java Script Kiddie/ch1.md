### Challenge Name: [Java Script Kiddie 1]
---

### Description:
>We have been given that problem involves js only

---

### Solution:

#### 1. Understanding the Challenge:
- We have to carefully inspect the source code of the page.

#### 2. Step-by-Step Solution:
- I inspect the page and see a bytes data is requested in the network tab I copy it store it locally
- now I read the page source and see there is a function assemble png, now I study it
```
javascript kiddie
<html>
	<head>    
		<script src="jquery-3.3.1.min.js"></script>
		<script>
			var bytes = [];
			$.get("bytes", function(resp) {
				bytes = Array.from(resp.split(" "), x => Number(x));
			});

			function assemble_png(u_in){
				var LEN = 16;
				var key = "0000000000000000";
				var shifter;
				if(u_in.length == LEN){
					key = u_in;
				}
				var result = [];
				for(var i = 0; i < LEN; i++){
					shifter = key[i] - 48;	//char to int
					for(var j = 0; j < (bytes.length / LEN); j ++){
						result[(j * LEN) + i] = bytes[(((j + shifter) * LEN) % bytes.length) + i]
					}
				}
				while(result[result.length-1] == 0){
					result = result.slice(0,result.length-1);
				}
				document.getElementById("Area").src = "data:image/png;base64," + btoa(String.fromCharCode.apply(null, new Uint8Array(result)));
				return false;
			}
		</script>
	</head>
	<body>

		<center>
			<form action="#" onsubmit="assemble_png(document.getElementById('user_in').value)">
				<input type="text" id="user_in">
				<input type="submit" value="Submit">
			</form>
			<img id="Area" src=""/>
		</center>

	</body>
</html>
```
- This is what function does - 
	- Take an array store it as a grid of 16 columns and then rotate each column by the value coressponding to the 16 digit long key
	- Now we only have to figure out the key
	- For this we use the fact that we know the first 16 bytes of a PNG image i.e. header and IHDR value
	- `89 50 4E 47 0D 0A 1A 0A 00 00 00 0D 49 48 44 52`
	- So I first convert the bytes array to a hex array and print it as a grid to analyze properly
	- Below is the code I used
- Code - 
```python
#got the bytes array which is requested
import numpy as np

from PIL import Image

byte_arr = r'156 255 80 255 117 10 239 248 152 253 120 232 36 127 116 255 151 235 25 172 215 0 56 102 219 174 30 15 36 188 93 90 249 36 32 45 123 73 191 151 236 241 151 68 144 250 157 130 1 180 20 85 213 2 157 248 68 255 250 13 60 66 249 82 187 157 29 222 29 30 0 252 126 251 95 0 174 72 194 108 29 101 70 21 121 40 26 132 73 119 254 237 73 192 96 219 137 80 89 71 0 145 1 152 0 69 254 71 0 65 68 35 0 0 119 114 13 222 68 119 1 0 78 40 155 111 95 90 164 0 26 2 0 245 186 0 84 0 0 233 145 46 110 49 48 16 78 223 135 64 197 10 0 120 0 243 252 62 144 188 21 61 1 110 148 208 22 114 160 31 156 17 45 59 72 237 74 218 0 8 32 123 136 65 179 150 32 56 206 43 240 9 156 225 69 54 226 158 106 148 62 48 1 232 173 0 239 248 243 206 82 255 241 252 56 55 152 132 108 181 78 254 175 251 60 183 38 231 63 123 204 48 43 13 131 4 113 75 243 215 32 200 144 195 29 233 196 63 3 190 139 207 89 28 107 159 185 101 59 120 121 12 245 116 64 96 250 187 241 234 231 207 213 239 119 191 233 71 205 127 144 40 251 253 173 186 246 10 227 252 202 242 163 74 237 33 75 49 205 74 154 165 126 231 30 231 232 199 118 65 211 98 204 7 250 244 141 155 243 123 82 137 252 35 183 201 132 91 252 37 244 56 188 86 125 103 216 248 215 146 144 149 21 164 233 219 127 127 207 208 30 154 111 203 63 127 141 231 146 5 20 4 81 239 38 36 19 191 63 61 183 223 215 205 210 239 168 135 148 201 39 248 212 191 160 151 116 19 150 99 249 141 111 188 0 225 193 61 73 140 160 56 23 53 48 5 99 100 175 250 125 151 253 12 150 85 41 72 206 97 52 79 88 196 130 26 157 254 185 181 42 146 217 255 24 125 155 88 111 116 167 62 238 36 52 95 57 54 126 233 184 143 46 183 234 73 183 108 163 228 218 233 129 44 169 191 74 0 30 126 245 10 249 245 241 65 191 245 73 209 50 140 26 72 132 223 181 204 200 123 185 186 183 218 175 228 249 75 180 91 229 252 193 203 187 253 52 166 28 117 119 13 238 134 74 227 127 71 251 237 50 191 61 76 230 90 241 178 221 233 202 254 211 228 156 60 202 241 71 49 24 90 187 3 245 247 159 124 157 250 227 18 150 50 49 101 86 235 162 234 57 124 108 116 245 226 190 28 43 129 220 86 245 85 107 38 215 223 119 242 72 140 213 103 209 194 70 30 96 111 204 128 234 55 184 247 205 49 227 5 220 101 80 171 155 217 87 33 26 173 127 187 128 253 215 111 203 54 210 243 29 237 148 204 235 202 131 191 191 211 157 54 147 104 188 87 4 251 25 17 185 219 247 124 135 228 176 223 135 196 157 130 215 206 124 122 136 248 28 23 175 56 104 209 253 47 161 236 61 252 147 140 86 102 185 82 110 231 91 251 245 216 243 254 236 176 127 134 31 135 152 251 90 0 216 127 102 56 99 56 64 204 61 95'

byte_arr = list(map(int,byte_arr.split()))
  
#converting to hex

for i in range(len(byte_arr)):

    byte_arr[i] = hex(byte_arr[i])[2:]

  
for row in range(int(len(byte_arr)/16)):

    for col in range(16):

        print(f'{byte_arr[16*row + col]:3}   ',end='')

    print()

#valid PNG header in hex

png_header = r'89 50 4E 47 0D 0A 1A 0A 00 00 00 0D 49 48 44 52'
 
key = [0]*16

key[0] = 6

key[1] = 6

key[2] = 9

key[3] = 6

key[4] = 7

key[5] = 0

key[6] = 5

key[7] = 9

key[8] = 6  #6 or 9

key[9] = 7  #7 or 8

key[10] = 8 #8 or 9

key[11] = 3

key[12] = 5

key[13] = 4

key[14] = 6

key[15] = 3

'''The script rotates each column based in the key value at that index so we just have to determine how much each column has to be rotated to make a valid png, which we can easily guess from the valid png header'''
  
result = byte_arr.copy()
 
for i in range(16):

    shift = int(key[i])  # get digit at position i

    for j in range(len(byte_arr) // 16):

        result[j*16 + i] = byte_arr[((j + shift) * 16) % len(byte_arr) + i]
           
for row in range(int(len(byte_arr)/16)):

    for col in range(16):

        print(f'{result[16*row + col]}   ',end='')

    print()
 
#convert to bytes

byte_data = bytes(int(h, 16) for h in result)

print(byte_data)
  
#convert to png
with open("output.png", "wb") as f:

    f.write(byte_data)
```
```
9c    ff    50    ff    75    a     ef    f8    98    fd    78    e8    24    7f    74    ff    
97    eb    19    ac    d7    0     38    66    db    ae    1e    f     24    bc    5d    5a
f9    24    20    2d    7b    49    bf    97    ec    f1    97    44    90    fa    9d    82
1     b4    14    55    d5    2     9d    f8    44    ff    fa    d     3c    42    f9    52
bb    9d    1d    de    1d    1e    0     fc    7e    fb    5f    0     ae    48    c2    6c
1d    65    46    15    79    28    1a    84    49    77    fe    ed    49    c0    60    db
89    50    59    47    0     91    1     98    0     45    fe    47    0     41    44    23
0     0     77    72    d     de    44    77    1     0     4e    28    9b    6f    5f    5a
a4    0     1a    2     0     f5    ba    0     54    0     0     e9    91    2e    6e    31
30    10    4e    df    87    40    c5    a     0     78    0     f3    fc    3e    90    bc
15    3d    1     6e    94    d0    16    72    a0    1f    9c    11    2d    3b    48    ed
4a    da    0     8     20    7b    88    41    b3    96    20    38    ce    2b    f0    9
9c    e1    45    36    e2    9e    6a    94    3e    30    1     e8    ad    0     ef    f8
f3    ce    52    ff    f1    fc    38    37    98    84    6c    b5    4e    fe    af    fb
3c    b7    26    e7    3f    7b    cc    30    2b    d     83    4     71    4b    f3    d7
20    c8    90    c3    1d    e9    c4    3f    3     be    8b    cf    59    1c    6b    9f
b9    65    3b    78    79    c     f5    74    40    60    fa    bb    f1    ea    e7    cf
d5    ef    77    bf    e9    47    cd    7f    90    28    fb    fd    ad    ba    f6    a
e3    fc    ca    f2    a3    4a    ed    21    4b    31    cd    4a    9a    a5    7e    e7
1e    e7    e8    c7    76    41    d3    62    cc    7     fa    f4    8d    9b    f3    7b
52    89    fc    23    b7    c9    84    5b    fc    25    f4    38    bc    56    7d    67
d8    f8    d7    92    90    95    15    a4    e9    db    7f    7f    cf    d0    1e    9a
6f    cb    3f    7f    8d    e7    92    5     14    4     51    ef    26    24    13    bf
3f    3d    b7    df    d7    cd    d2    ef    a8    87    94    c9    27    f8    d4    bf
a0    97    74    13    96    63    f9    8d    6f    bc    0     e1    c1    3d    49    8c
a0    38    17    35    30    5     63    64    af    fa    7d    97    fd    c     96    55
29    48    ce    61    34    4f    58    c4    82    1a    9d    fe    b9    b5    2a    92
d9    ff    18    7d    9b    58    6f    74    a7    3e    ee    24    34    5f    39    36    
7e    e9    b8    8f    2e    b7    ea    49    b7    6c    a3    e4    da    e9    81    2c
a9    bf    4a    0     1e    7e    f5    a     f9    f5    f1    41    bf    f5    49    d1
32    8c    1a    48    84    df    b5    cc    c8    7b    b9    ba    b7    da    af    e4
f9    4b    b4    5b    e5    fc    c1    cb    bb    fd    34    a6    1c    75    77    d
ee    86    4a    e3    7f    47    fb    ed    32    bf    3d    4c    e6    5a    f1    b2
dd    e9    ca    fe    d3    e4    9c    3c    ca    f1    47    31    18    5a    bb    3
f5    f7    9f    7c    9d    fa    e3    12    96    32    31    65    56    eb    a2    ea
39    7c    6c    74    f5    e2    be    1c    2b    81    dc    56    f5    55    6b    26
d7    df    77    f2    48    8c    d5    67    d1    c2    46    1e    60    6f    cc    80
ea    37    b8    f7    cd    31    e3    5     dc    65    50    ab    9b    d9    57    21
1a    ad    7f    bb    80    fd    d7    6f    cb    36    d2    f3    1d    ed    94    cc
eb    ca    83    bf    bf    d3    9d    36    93    68    bc    57    4     fb    19    11
b9    db    f7    7c    87    e4    b0    df    87    c4    9d    82    d7    ce    7c    7a
88    f8    1c    17    af    38    68    d1    fd    2f    a1    ec    3d    fc    93    8c
56    66    b9    52    6e    e7    5b    fb    f5    d8    f3    fe    ec    b0    7f    86
1f    87    98    fb    5a    0     d8    7f    66    38    63    38    40    cc    3d    5f
```
- See know I can easily guess the first 16 bytes and I get the key ass follow
- key = `66967059(6/9)(7/8)(8/9)35463`
-  Note we have multiple options for some places however I was lucky enough that the first key in fact worked
- I rotated each column with corresponding key value, then converted the array into bytes and finally wrote the binary data into a file and named it as .png
- The image had a qr which I scanned to get the flag
- ![Pasted image 20250706162900](Pasted%20image%2020250706162900.png)
- flag - picoCTF{ce96332407ef1381c0bcc59e4154afc8}
