### Challenge Name: [network_attacks]
---

### Description:
>Run the python file and make a change in the value of key  = 'buy'

---

### Solution:

#### 1. Understanding the Challenge:
- Learnt how to send and receive json data from a website

#### 2. Step-by-Step Solution:
Just change the value of the key = 'buy' from 'clothes' to 'flag'
```python
from pwn import * # pip install pwntools

import json

  

HOST = "socket.cryptohack.org"

PORT = 11112

  

r = remote(HOST, PORT)

  
  

def json_recv():

    line = r.readline()

    return json.loads(line.decode())

  

def json_send(hsh):

    request = json.dumps(hsh).encode()

    r.sendline(request)

  
  

print(r.readline())

print(r.readline())

print(r.readline())

print(r.readline())

  

request = {

    "buy": "clothes"  #change clothes to flag

}

json_send(request)

  

response = json_recv()

  

print(response)
```