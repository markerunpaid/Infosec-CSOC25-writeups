### Challenge Name: [File Types]
---

### Description:
>This file was found among some files marked confidential but my pdf reader cannot read it, maybe yours can.You can download the file from [here](https://artifacts.picoctf.net/c/81/Flag.pdf).
---

### Solution:

#### 1. Understanding the Challenge:
- Challenge says files are hidden inside the file

#### 2. Tools Used:
- [ ] Following python libraries - 
	- [ ] ar
	- [ ] gzip
	- [ ] lzip
	- [ ] lz4
	- [ ] lzma
	- [ ] lzop
	- [ ] xz

#### 3. Step-by-Step Solution:
-  **File Type Check**  
    Suspecting something unusual, I checked the actual file type. It turned out that the file was not a real PDF, but rather a shell archive (`.shar`) — a self-extracting shell script.
- **Extracting the Archive**  
    I renamed the file with a `.sh` extension, made it executable, and ran it. This script unpacked a file named `flag`.
- The `flag` file was identified as an ar archive. I used binwalk to extract its contents, which resulted in a new folder containing a file named `64`.
- The `64` file turned out to be a gzip-compressed file. I extracted it, which produced another file also named `flag`.
- This next `flag` was a lzip-compressed file. I extracted it to reveal a new file named `flag.out`
- The `flag.out` file was LZ4-compressed. After extraction, I got `flag2.out`.
- This time, the file was LZMA-compressed, but extraction required renaming due to a missing suffix. After renaming, I successfully extracted it and obtained a file named `flag2`.
- The `flag2` file was in LZOP format. Again rename it to match the extension before extracting. This gave me `flag3`.
- `flag3` turned out to be another lzip-compressed file. Extracting it produced `flag3.out`.
- The final compressed file was in XZ format. After renaming and extracting, I finally obtained a readable text file.
- The text file contained hexadecimal string. I decoded this using `xxd -r -p` and got the flag
    
```bash
darshit_2802@LAPTOP-LN6N198R:~$ file Flag.pdf
Flag.pdf: shell archive text
darshit_2802@LAPTOP-LN6N198R:~$ cp Flag.pdf Flag.sh
darshit_2802@LAPTOP-LN6N198R:~$ chmod +x Flag.sh
darshit_2802@LAPTOP-LN6N198R:~$ ./Flag.sh
x - created lock directory _sh00048.
x - extracting flag (text)
x - removed lock directory _sh00048.
darshit_2802@LAPTOP-LN6N198R:~$ file flag
flag: current ar archive
darshit_2802@LAPTOP-LN6N198R:~$ binwalk -e flag
darshit_2802@LAPTOP-LN6N198R:~$ cd _flag.extracted/
darshit_2802@LAPTOP-LN6N198R:~/_flag.extracted$ file 64
64: gzip compressed data
darshit_2802@LAPTOP-LN6N198R:~/_flag.extracted$ binwalk -e 64
darshit_2802@LAPTOP-LN6N198R:~/_flag.extracted$ cd _64.extracted/
darshit_2802@LAPTOP-LN6N198R:~/_64.extracted$ file flag
flag: lzip compressed data
darshit_2802@LAPTOP-LN6N198R:~/_64.extracted$ lzip -d -k flag
darshit_2802@LAPTOP-LN6N198R:~/_64.extracted$ file flag.out
flag.out: LZ4 compressed data
darshit_2802@LAPTOP-LN6N198R:~/_64.extracted$ lz4 -d flag.out flag2.out
darshit_2802@LAPTOP-LN6N198R:~/_64.extracted$ file flag2.out
flag2.out: LZMA compressed data
darshit_2802@LAPTOP-LN6N198R:~/_64.extracted$ mv flag2.out flag2.lzma
darshit_2802@LAPTOP-LN6N198R:~/_64.extracted$ lzma -d -k flag2.lzma
darshit_2802@LAPTOP-LN6N198R:~/_64.extracted$ file flag2
flag2: LZOP compressed data
darshit_2802@LAPTOP-LN6N198R:~/_64.extracted$ mv flag2 flag2.lzop
darshit_2802@LAPTOP-LN6N198R:~/_64.extracted$ lzop -d -k flag2.lzop -o flag3
darshit_2802@LAPTOP-LN6N198R:~/_64.extracted$ file flag3
flag3: lzip compressed data
darshit_2802@LAPTOP-LN6N198R:~/_64.extracted$ lzip -d -k flag3
darshit_2802@LAPTOP-LN6N198R:~/_64.extracted$ file flag3.out
flag3.out: XZ compressed data
darshit_2802@LAPTOP-LN6N198R:~/_64.extracted$ mv flag3.out flag4.xz
darshit_2802@LAPTOP-LN6N198R:~/_64.extracted$ xz -d -k flag4.xz
darshit_2802@LAPTOP-LN6N198R:~/_64.extracted$ file flag4
flag4: ASCII text
darshit_2802@LAPTOP-LN6N198R:~/_64.extracted$ cat flag4
7069636f4354467b66316c656e406d335f6d406e3170756c407431306e5f6630725f3062326375723137795f33343765616536357d0a
darshit_2802@LAPTOP-LN6N198R:~/_64.extracted$ xxd -r -p flag4
picoCTF{f1len@m3_m@n1pul@t10n_f0r_0b2cur17y_347eae65}
```
- The flag - picoCTF{f1len@m3_m@n1pul@t10n_f0r_0b2cur17y_347eae65}