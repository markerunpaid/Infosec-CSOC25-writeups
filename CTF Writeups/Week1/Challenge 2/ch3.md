### Challenge Name: [### tunn3l v1s10n]
---

### Description:
>We found this [file](https://mercury.picoctf.net/static/21c07c9dd20cd9f2459a0ae75d99af6e/tunn3l_v1s10n). Recover the flag.

---

### Solution:

#### 1. Understanding the Challenge:
- Challenge says to recover the file which suggests the binary data might be modified.

#### 2. Tools Used:
- [ ] hexedit

#### 3. Step-by-Step Solution:
- I compared the original files hexdata to a sample bmp.
- I found the DIB header was different and also the `bfOffBits` - Offset (in bytes) from start of file to pixel data
- The offset for most bmp files is 36 00 00 00 which was different here, so I made the two changes
- ![Screenshot 2025-07-04 182347](Screenshot%202025-07-04%20182347.png)![Screenshot 2025-07-04 182521](Screenshot%202025-07-04%20182521.png)
- You can see the changes I made
- Now we can open the image![Screenshot 2025-07-04 182541](Screenshot%202025-07-04%20182541.png)
- This is some sort of joke you can see the `nota flag`
- Now for the following part I was totally stuck, I tried zsteg, read the image data, did alot of stuff but was not able to interpret so I read some hints and got to know the image has been cropped
- The size of the image is 2.9 MB  (we can get this data easily from exiftool)
	- width = 1134
	- height = 306
	- estimated size = `1134*306*3/1048576 = 0.99 MB`
	- which means there is soo much extra space so we can extend a dimension of the image
	- We increase the height to 830 pixels
	- Now we want to know what changes we should make in hex data
		- Conversion goes as follows - 
		- 830 =00 00 03 3E (in hex 4 bytes)
		- uses `Little Endian` in which bytes are stored in reverse order
		- Little endian = 3E 03 00 00
		- So we change the hex bit height which is at 22 offset
		- ![Screenshot 2025-07-04 182759](Screenshot%202025-07-04%20182759.png)
- After this we finally get our flag
	- ![Screenshot 2025-07-04 182748](Screenshot%202025-07-04%20182748.png)
- Flag - picoCTF{qu1t3_a_v13w_2020}