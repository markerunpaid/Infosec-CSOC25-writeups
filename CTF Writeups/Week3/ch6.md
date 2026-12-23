### Challenge Name: [Who are you]
---

### Description:
>Let me in. Let me iiiiiiinnnnnnnnnnnnnnnnnnnn [http://mercury.picoctf.net:38322/](http://mercury.picoctf.net:38322/)

---

### Solution:

#### 1. Understanding the Challenge:
- We are asked to visit a website which imposes several conditions on the user.

#### 2. Tools Used:
- [ ] Mod Header (chrome)

#### 3. Step-by-Step Solution:
- First the website shows -
	- *Only people who use the official PicoBrowser are allowed on this site!*
	- This suggests we have to do something with browser name, I got to know that we change user agent which is diff for all browsers to mimic another browser while using other
	- ![Pasted image 20250706000940](Pasted%20image%2020250706000940.png)
	- Here I change it to `PicoBrowser`
- `I don't trust users visiting from another site.`
	- Now I change need to change the referer header which tells the page what previous page has directed user to this
	- For this I used `Mod Header` extension on chrome
	- I also got to read about a lot of headers from their webpage - `https://modheader.com/usecases/headers/`
	- I add header --> referer : http://mercury.picoctf.net:38322/ (website itself)
- `Sorry, this site only worked in 2018.`
	- Now I change date header to year 2018
	- header --> Date: Sun, 06 Nov 1994 08:49:37 GMT
- `I don't trust users who can be tracked.`
	- Now I see there is a header called DNT(Do not Track), requests that a web application disables either its tracking or cross-site user tracking of an individual user
	- So i set it to 1
	- header --> DNT : 1
- This website is only for people from Sweden.
	- Ok for the location there is X-Forwarded For header which tell's the ip address of the client who has made the request
	- It is popular for location spoofing
	- I change it to a Sweden's ip (easily available on google)
	- header --> X-Forwarded For : _192.44.242.19_
- You're in Sweden but you don't speak Swedish?
	- I search for language on Mod Header's page(mentioned earlier) and got to know about Accept Language header which tells what is the preferred language for the requested content
	- I change it to sweden and swedish
	- header --> Accept-Language : sv-SE
- Yes we finally got the flag, below is the final page that shows all the added headers
- ![Pasted image 20250706002604](Pasted%20image%2020250706002604.png)
- flag - picoCTF{http_h34d3rs_v3ry_c0Ol_much_w0w_b22d773c}