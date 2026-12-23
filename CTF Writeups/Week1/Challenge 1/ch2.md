### Challenge Name: [Task 14]
---

### Description:
>We have been asked to inspect a disk drive and see if we can retrieve some information.

---

### Solution:

#### 1. Understanding the Challenge:
- We have been asked to use FKT Imager to study a disk.

#### 2. Tools Used:
- [ ] FKT Imager

#### 3. Step-by-Step Solution:
- What is the malware C2 server?
	- I found a file secretchat.txt which contains the answer to the first problem
	- ![Pasted image 20250704133729](Pasted%20image%2020250704133729.png)
	- Answer - mcgreedysecretc2.thm
- What is the file inside the deleted zip archive?
	- ![Pasted image 20250704133856](Pasted%20image%2020250704133856.png)
	- File - JuicyTomaTOY.exe
- What flag is hidden in one of the deleted PNG files?
	- Upon so much searching I eventually started doing text search in PNGs in HEX mode and yes I found the flag in potrait.png
	- ![Screenshot 2025-07-04 134040](Screenshot%202025-07-04%20134040.png)
	- Flag - THM{byt3-L3vel_@n4Lys15}
- What is the SHA1 hash of the physical drive and forensic image?
	- This is easy and has been shown in the prompt
	- Go to file and then choose verify drive/image
	- ![Pasted image 20250704134524](Pasted%20image%2020250704134524.png)
	- SHA1 hash - 39f2dea6ffb43bf80d80f19d122076b3682773c2