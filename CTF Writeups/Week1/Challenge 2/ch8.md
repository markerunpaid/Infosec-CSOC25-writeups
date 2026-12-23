### Challenge Name: [HideMe]
---

### Description:
>Every file gets a flag.The SOC analyst saw one image been sent back and forth between two people. They decided to investigate and found out that there was more than what meets the eye [here](https://artifacts.picoctf.net/c/261/flag.png).
---

### Solution:

#### 1. Understanding the Challenge:
- Challenge says files are hidden inside the image, which suggest we can use binwalk

#### 2. Tools Used:
- [ ] Following python libraries - 
	- [ ] binwalk

#### 3. Step-by-Step Solution:
- I applied binwalk on the image
- It gave me a directory secret
- secret contained an image
- On seeing that image I saw the flag, it was simply image of the flag
```sh
darshit_2802@LAPTOP-LN6N198R:~/hideme$ binwalk -e flag.png

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             PNG image, 512 x 504, 8-bit/color RGBA, non-interlaced
41            0x29            Zlib compressed data, compressed
39739         0x9B3B          Zip archive data, at least v1.0 to extract, name: secret/
39804         0x9B7C          Zip archive data, at least v2.0 to extract, compressed size: 2858, uncompressed size: 3015, name: secret/flag.png
42897         0xA791          End of Zip archive, footer length: 22

darshit_2802@LAPTOP-LN6N198R:~/hideme$ cd _flag.png.extracted/
darshit_2802@LAPTOP-LN6N198R:~/hideme/_flag.png.extracted$ ls
29.zlib  9B3B.zip  secret
darshit_2802@LAPTOP-LN6N198R:~/hideme/_flag.png.extracted$ cd secret/
darshit_2802@LAPTOP-LN6N198R:~/hideme/_flag.png.extracted/secret$ ls
flag.png
darshit_2802@LAPTOP-LN6N198R:~/hideme/_flag.png.extracted/secret$ gimp flag.png
```
![Pasted image 20250703204540](Pasted%20image%2020250703204540.png)
- The flag - picoCTF{Hiddinng_An_imag3_within_an_ima9e_96539bea}