### Challenge Name: [Gremlins on the Wire 1]
---

### Description:
>The Brewmaster File server has gremlins in the system! They are making a mess of things! Our beer recipes are missing. Hopefully, those were backed up somewhere. For now we just want to understand some of the behavior in this PCAP that Jack captured.

What is the banner of the service the remote system connected to?

### Solution:

#### 1. Understanding the Challenge:
- We were provided with a zip file and asked some info.
#### 2. Tools Used:
- [ ] basic linux tools

#### 3. Step-by-Step Solution:
- I downloaded the file and extracted it
- It contained a pcap capture file
- The pcap files contain network packet data captured from a network-
	- headers
	- payloads
	- timestamps
	- protocols
	- ips and macs or source and destination
 - I printed the file and used grep to see the flag, however there were a lot of fake flags and they were even printed multiple times to make the things tough
 - So I used little knowledge of `regex` and printed only the matching part with `-o` flag and aslo printed only the uniq falgs
```bash
darshit_2802@LAPTOP-LN6N198R:~/gremlins$ strings spooky.pcap | grep -oi 'hnh{[^ ]*}' | sort | uniq -c
     14 HnH{AlrightItsHere}
      1 HnH{BewHaHa}
      1 HnH{BewHa}
     13 HnH{Booooooooo0o0o0o0}
     14 HnH{Booooooooo0}
     13 HnH{Booooooo}
     14 HnH{Boooooo}
      1 HnH{BrewHaHa}
     14 HnH{BrewHaha}
     14 HnH{HaHaNoHereHere}
     14 HnH{HaHaNoHere}
     13 HnH{HaHaNo}
     14 HnH{ItReallyIsThisOne}
     14 HnH{ItsThis1}
     14 HnH{Jackelope}
     13 HnH{TheRealOne}
     13 HnH{TheRealRealOne}
      1 HnH{Welcom3BooooMaster}
     14 HnH{Zzzz}
```
- Now I tried those flags which occurred only once.
- The real flag was - HnH{Welcom3BooooMaster}