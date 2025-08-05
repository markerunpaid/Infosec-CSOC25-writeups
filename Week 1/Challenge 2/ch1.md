### Challenge Name: [Information]
---

### Description:
>Files can always be changed in a secret way. Can you find the flag? [cat.jpg](https://mercury.picoctf.net/static/a614a27d4cb251d04c7d2f3f3f76a965/cat.jpg)

---

### Solution:

#### 1. Understanding the Challenge:
- We have to inspect the image for the flag

#### 2. Tools Used:
- [ ] Following python libraries - 
	- [ ] base64
	- [ ] exiftool

#### 3. Step-by-Step Solution:
- I first inspect the image using exiftool
- In the metadata I found the license to be suspicious
- On decoding it with base64 it turned out to be the flag
```sh
darshit_2802@LAPTOP-LN6N198R:~$ exiftool cat.jpg
ExifTool Version Number         : 12.76
File Name                       : cat.jpg
Directory                       : .
File Size                       : 878 kB
File Modification Date/Time     : 2025:06:18 08:00:45+00:00
File Access Date/Time           : 2025:07:03 14:07:40+00:00
File Inode Change Date/Time     : 2025:06:18 08:00:59+00:00
File Permissions                : -rw-r--r--
File Type                       : JPEG
File Type Extension             : jpg
MIME Type                       : image/jpeg
JFIF Version                    : 1.02
Resolution Unit                 : None
X Resolution                    : 1
Y Resolution                    : 1
Current IPTC Digest             : 7a78f3d9cfb1ce42ab5a3aa30573d617
Copyright Notice                : PicoCTF
Application Record Version      : 4
XMP Toolkit                     : Image::ExifTool 10.80
License                         : cGljb0NURnt0aGVfbTN0YWRhdGFfMXNfbW9kaWZpZWR9
Rights                          : PicoCTF
Image Width                     : 2560
Image Height                    : 1598
Encoding Process                : Baseline DCT, Huffman coding
Bits Per Sample                 : 8
Color Components                : 3
Y Cb Cr Sub Sampling            : YCbCr4:2:0 (2 2)
Image Size                      : 2560x1598
Megapixels                      : 4.1
darshit_2802@LAPTOP-LN6N198R:~$ echo "cGljb0NURnt0aGVfbTN0YWRhdGFfMXNfbW9kaWZpZWR9" | base64 -d
picoCTF{the_m3tadata_1s_modified}darshit_2802@LAPTOP-LN6N198R:~$
```
- The flag - picoCTF{the_m3tadata_1s_modified}