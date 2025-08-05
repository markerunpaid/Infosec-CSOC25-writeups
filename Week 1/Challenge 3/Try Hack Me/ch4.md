### Challenge Name: [Unveil]
---

### Description:
>What cryptocurrency does the attacker own a cryptocurrency wallet for?
>What is the attacker's cryptocurrency wallet address?
>What mining pool did the attacker receive payments from on January 23, 2021 UTC?
>What other cryptocurrency did the attacker exchange with using their cryptocurrency wallet?

---

### Solution:

#### 1. Understanding the Challenge:
- We have to find the cryptocurrency and it's wallet's adress.

#### 2. Step-by-Step Solution:
- On his github I found several repos, one of which was ETH
- It had a file 'mining script' which was edited.
- Below are both the versions of the file
```bash
miningscript
stratum://0xa102397dbeeBeFD8cD2F73A89122fCdB53abB6ef.Aiko:pswd@eu1.ethermine.org:4444
stratum://ethwallet.workerid:password@miningpool:port
```
- Everything from the new version corressponds to the old version
- On matching we get -
	- ethwallet - 0xa102397dbeeBeFD8cD2F73A89122fCdB53abB6ef
	- workerid - Aiko
	- password - pswd
	- miningpool - eu1.ethermine.org
	- port - 4444
- Thus our answer is
	- cryptocurrency - Ethereum
	-  wallet address - 0xa102397dbeeBeFD8cD2F73A89122fCdB53abB6ef
- Now we need information about his wallet, for this we see if there is any such site which contains logs of transactions
- Etherscan.io is one
- I go to the website
- I got his transactions 
- I check for 23 Jan 2021
	```
 	0xde6bf2f4ee82f9176a2c491aef75737e4a2c7be38e48bdedbc10aba5dbb996fd   Transfer      11714008	1621 days ago	 Ethermine IN	 0xa102397d...B53abB6ef                0.050073325 ETH	0.000021
     ```
- We can see the pool is Ethermine
- Also I see a transaction to -
	- Tether : USDT stable coin
- So -
	- mining pool - Ethermine
	- other cryptocurrency - Tether