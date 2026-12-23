### Challenge Name: [Advance potion making]
---

### Description:
>Ron just found his own copy of advanced potion making, but its been corrupted by some kind of spell. Help him recover it!
https://artifacts.picoctf.net/picoMini+by+redpwn/Forensics/advanced-potion-making/advanced-potion-making
---
---

### Solution:

#### 1. Understanding the Challenge:
- Challenge says the flag is hidden in the file but it's corrupted, this immediately suggests there might be wrong byte data or header

#### 2. Tools Used:
- Hexeditor
#### 3. Step-by-Step Solution:
- I first printed hex data using hexeditor
```bash
0000   89 50 42 11  0D 0A 1A 0A  00 12 13 14  49 48 44 52  00 00 09 90  .PB.........IHDR....
00000014   00 00 04 D8  08 02 00 00  00 04 2D E7  78 00 00 00  01 73 52 47  ..........-.x....sRG
00000028   42 00 AE CE  1C E9 00 00  00 04 67 41  4D 41 00 00  B1 8F 0B FC  B.........gAMA......
```
- On seeing this 'gamma' 'sRG' etc we guess it might be an image, so I checked headers for famous image formats like png, jpeg, jpg
- I also compare this with a normal png file to figure out the wrong bytes
- ![Pasted image 20250704150442](Pasted%20image%2020250704150442.png)
- Upon searching I found the first 8 bytes also called magic numbers must be same for all the pngs.
- On studying I found about iHDR header in our image they are wrong too so i fix them
- Yes now we can open the png after correcting the headers but it's a big all red image so I think I have to do something with layers
- ![Pasted image 20250704152333](Pasted%20image%2020250704152333.png)
- I changed the background color and here we got out flag.
- Flag - picoCTF{w1z4rdry}