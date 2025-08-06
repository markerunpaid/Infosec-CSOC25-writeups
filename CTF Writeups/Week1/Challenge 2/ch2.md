### Challenge Name: [Matryoshka doll]
---

### Description:
>Matryoshka dolls are a set of wooden dolls of decreasing size placed one inside another. What's the final one? Image: [this](https://mercury.picoctf.net/static/2978e1270538613cd8181c7b0dabe9bd/dolls.jpg)

---

### Solution:

#### 1. Understanding the Challenge:
- Challenge says files are hidden inside the image, which suggest we can use binwalk

#### 2. Tools Used:
- [ ] Following python libraries - 
	- [ ] binwalk

#### 3. Step-by-Step Solution:
- I applied binwalk on dolls.jpg
- It gave me some base image
- I applied binwalk again on the image and it again gave some other base images
- I did the above steps until we finally got falg.txt
```sh
darshit_2802@LAPTOP-LN6N198R:~/doll$ binwalk -e doll.jpg

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             PNG image, 594 x 1104, 8-bit/color RGBA, non-interlaced
3226          0xC9A           TIFF image data, big-endian, offset of first image directory: 8
272492        0x4286C         Zip archive data, at least v2.0 to extract, compressed size: 378942, uncompressed size: 383937, name: base_images/2_c.jpg
651600        0x9F150         End of Zip archive, footer length: 22

darshit_2802@LAPTOP-LN6N198R:~/doll$ ls
_doll.jpg.extracted  doll.jpg
darshit_2802@LAPTOP-LN6N198R:~/doll$ cd _doll.jpg.extracted/
darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted$ ls
4286C.zip  base_images
darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted$ cd base_images/
darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted/base_images$ ls
2_c.jpg
darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted/base_images$ binwalk -e 2_c.jpg

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             PNG image, 526 x 1106, 8-bit/color RGBA, non-interlaced
3226          0xC9A           TIFF image data, big-endian, offset of first image directory: 8
187707        0x2DD3B         Zip archive data, at least v2.0 to extract, compressed size: 196042, uncompressed size: 201444, name: base_images/3_c.jpg
383804        0x5DB3C         End of Zip archive, footer length: 22
383915        0x5DBAB         End of Zip archive, footer length: 22

darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted/base_images$ ls
2_c.jpg  _2_c.jpg.extracted
darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted/base_images$ cd _2_c.jpg.extracted/
darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted/base_images/_2_c.jpg.extracted$ ls
2DD3B.zip  base_images
darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted/base_images/_2_c.jpg.extracted$ cd base_images/
darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted/base_images/_2_c.jpg.extracted/base_images$ ls
3_c.jpg
darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted/base_images/_2_c.jpg.extracted/base_images$ binwalk -e 3_c.jpg

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             PNG image, 428 x 1104, 8-bit/color RGBA, non-interlaced
3226          0xC9A           TIFF image data, big-endian, offset of first image directory: 8
123606        0x1E2D6         Zip archive data, at least v2.0 to extract, compressed size: 77650, uncompressed size: 79806, name: base_images/4_c.jpg
201422        0x312CE         End of Zip archive, footer length: 22

darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted/base_images/_2_c.jpg.extracted/base_images$ ls
3_c.jpg  _3_c.jpg.extracted
darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted/base_images/_2_c.jpg.extracted/base_images$ cd _3_c.jpg.extracted/
darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted/base_images/_2_c.jpg.extracted/base_images/_3_c.jpg.extracted$ ls
1E2D6.zip  base_images
darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted/base_images/_2_c.jpg.extracted/base_images/_3_c.jpg.extracted$ cd base_images/
darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted/base_images/_2_c.jpg.extracted/base_images/_3_c.jpg.extracted/base_images$ ls
4_c.jpg
darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted/base_images/_2_c.jpg.extracted/base_images/_3_c.jpg.extracted/base_images$ binwalk -e 4_c.jpg

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             PNG image, 320 x 768, 8-bit/color RGBA, non-interlaced
3226          0xC9A           TIFF image data, big-endian, offset of first image directory: 8
79578         0x136DA         Zip archive data, at least v2.0 to extract, compressed size: 62, uncompressed size: 81, name: flag.txt
79784         0x137A8         End of Zip archive, footer length: 22

darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted/base_images/_2_c.jpg.extracted/base_images/_3_c.jpg.extracted/base_images$ ls
4_c.jpg  _4_c.jpg.extracted
darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted/base_images/_2_c.jpg.extracted/base_images/_3_c.jpg.extracted/base_images$ cd _4_c.jpg.extracted/
darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted/base_images/_2_c.jpg.extracted/base_images/_3_c.jpg.extracted/base_images/_4_c.jpg.extracted$ ls
136DA.zip  flag.txt
darshit_2802@LAPTOP-LN6N198R:~/doll/_doll.jpg.extracted/base_images/_2_c.jpg.extracted/base_images/_3_c.jpg.extracted/base_images/_4_c.jpg.extracted$ cat flag.txt
picoCTF{4cf7ac000c3fb0fa96fb92722ffb2a32}
```
- The flag - picoCTF{4cf7ac000c3fb0fa96fb92722ffb2a32}