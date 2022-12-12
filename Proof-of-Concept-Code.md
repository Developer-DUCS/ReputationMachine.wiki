A collection of our research into reputation systems and blockchain technologies.

## Table of Contents
1. [Write to Blockchain BTC](#proof-of-concept-code-btc)
2. [Write to Blockchain ETH](#proof-of-concept-code-eth)
3. [ECDSA, EC Cryptography and Base58/64 Encoding](#ecdsa-eliptic-curve-cryptography-and-base58-encoding)
4. [Flask Web Server](#flask-web-server)
5. [Receipt Generation](#receipt-generation)

<details>
<summary><font size="7">Proof of Concept Code BTC & ETH</font></summary>

### Proof of Concept Code BTC

btc-t-balance.py

```python
#!/usr/bin/python
#File Name: btc-t-balance.py
#Author: Jon Sigman
#Date: September
#Description: This is a simple btc testnet wallet implemented in 3 python files.

#
# WARNING: The publishing of private keys is a bad security practice.
# This is throw away demonstration code and thus we have published 
# private keys that contain no value and will not be re-used.
#
#faucet used: https://coinfaucet.eu/en/btc-testnet/


from bit import PrivateKeyTestnet

print("=============== WALLET INFO ================")

my_key = PrivateKeyTestnet('cMdhiGjjbpk9fYm1scMWK7zj9N1feuM1CA6ofcUU5QeUvrZu6fKG')
print("Wallet 1 Version: " + my_key.version)
print("Wallet 1 wif: " + my_key.to_wif())
print("Wallet 1 Address: " + my_key.address)

print("   ")

my_key2 = PrivateKeyTestnet('cVCW7J3VxsEj2mU9UtThhfkAZDmCtnHdrNgTQQakG5Yrwk4NqdXm')
print("Wallet 2 Version: " + my_key2.version)
print("Wallet 2 wif: " + my_key2.to_wif())
print("Wallet 2 Address: " + my_key2.address)

print ("    ")
print("================ BALANCES ==================")
print("wallet 1 balance: " + my_key.get_balance('btc'))
print("balnce of real btc in usd: " + my_key.balance_as('usd'))

print ("    ")

print("wallet 2 balance: " + my_key2.get_balance('btc'))
print("balnce of real btc in usd: " + my_key2.balance_as('usd'))

print("============================================")
```

w1-w2-transaction.py
```python
!/usr/bin/python
#File Name: w1-w2-transaction.py
#Author: Jon Sigman
#Date: September
#Description: This is a simple btc testnet wallet implemented in 3 python files.

#
# WARNING: The publishing of private keys is a bad security practice.
# This is throw away demonstration code and thus we have published 
# private keys that contain no value and will not be re-used.
#
#faucet used: https://coinfaucet.eu/en/btc-testnet/

from bit import PrivateKeyTestnet

embd_msg_flg = False

my_key = PrivateKeyTestnet('cMdhiGjjbpk9fYm1scMWK7zj9N1feuM1CA6ofcUU5QeUvrZu6fKG')
print("=============== WALLET INFO ================")
print("Wallet 1 Version: " + my_key.version)
print("Wallet 1 wif: " + my_key.to_wif())
print("Wallet 1 Address: " + my_key.address)

print("    ")

print("wallet 1 balance: " + my_key.get_balance('btc'))
print("balance of real btc in usd: " + my_key.balance_as('usd'))

print("    ")

tx_amnt = input("Please choose the ammount of testnet btc to send to wallet 2 (in usd): ")
tx_amnt = int(tx_amnt)
print("    ")
msg = input("Would you like to embed a message into the blockchain? (y/n): ")
if msg == 'y':
    embd_msg = input("Please type the message you would like to embed: ")
    embd_msg_flg = True
else:
    print ("Skipping embedded message")

print("    ")

print("============ TRANSACTION =============")
if embd_msg_flg is True: 
    tx_hash = my_key.send([('n15D7cyxEY5gp738g3DpzYPbHF6ZFsGxRG', tx_amnt, 'usd')],message=embd_msg)
    print("message added to transaction: " + embd_msg)
else:
    tx_hash = my_key.send([('n15D7cyxEY5gp738g3DpzYPbHF6ZFsGxRG', tx_amnt, 'usd')])
    print("message not added")
print("transaction hash: " + tx_hash)
print("======================================")

```

w2-w1-transaction.py
```python
!/usr/bin/python
#File Name: w2-w1-transaction.py
#Author: Jon Sigman
#Date: September
#Description: This is a simple btc testnet wallet implemented in 3 python files.

#
# WARNING: The publishing of private keys is a bad security practice.
# This is throw away demonstration code and thus we have published 
# private keys that contain no value and will not be re-used.
#
#faucet used: https://coinfaucet.eu/en/btc-testnet/

from bit import PrivateKeyTestnet

embd_msg_flg = False

my_key2 = PrivateKeyTestnet('cVCW7J3VxsEj2mU9UtThhfkAZDmCtnHdrNgTQQakG5Yrwk4NqdXm')
print("=============== WALLET INFO ================")
print("Wallet 2 Version: " + my_key2.version)
print("Wallet 2 wif: " + my_key2.to_wif())
print("Wallet 2 Address: " + my_key2.address)

print("    ")

print("wallet 2 balance: " + my_key2.get_balance('btc'))
print("balance of real btc in usd: " + my_key2.balance_as('usd'))

print("    ")

tx_amnt = input("Please choose the ammount of testnet btc to send to wallet 1 (in usd): ")
tx_amnt = int(tx_amnt)
print("    ")
msg = input("Would you like to embed a message into the blockchain? (y/n): ")
if msg == 'y':
    embd_msg = input("Please type the message you would like to embed: ")
    embd_msg_flg = True
else:
    print ("Skipping embedded message")

print("    ")
print("============ TRANSACTION =============")
if embd_msg_flg is True:
    tx_hash = my_key2.send([('muTp6WcLLmqG888rxKN6ZAe9mZzVPvwhbp', tx_amnt, 'usd')],message=embd_msg)
    print("message added to transaction: " + embd_msg)
else:
    tx_hash = my_key2.send([('muTp6WcLLmqG888rxKN6ZAe9mZzVPvwhbp', tx_amnt, 'usd')])
print("transaction hash: " + tx_hash)
print("======================================")
```

### Proof of Concept Code ETH

eth-t-balance.py
```python
!/usr/bin/python
#File Name: eth-t-balance.py
#Author: Jon Sigman
#Date: September
#Description: This is a simple ropsten-eth testnet wallet implemented in 3 python files.

#
# WARNING: The publishing of private keys is a bad security practice.
# This is throw away demonstration code and thus we have published 
# private keys that contain no value and will not be re-used.
#
from web3 import Web3, HTTPProvider
import json
from hexbytes import HexBytes

w3 = Web3(Web3.HTTPProvider("YOUR-API-HERE"))
print("    ")
print("=============== Network Status ================")
print("connected to ROPSTEN test network: " + str(w3.isConnected()))
print("    ")

print("=============== WALLET INFO ===================")
wallet1 = w3.eth.account.privateKeyToAccount('0xd8084de439024c75308cbbfe74e6258854f05dbee5377c911aff51524e67b098')
print("wallet1: _address: " + wallet1._address)
print("wallet1: _pirvate_key: " + wallet1._private_key.hex())

wallet2 = w3.eth.account.privateKeyToAccount('0x03451a230c78e69276fa6f16f394a9477eb2abbb23d1ab45a91b73263e803f54')
print("wallet2: _address: " + wallet2._address)
print("wallet2: _pirvate_key: " + wallet2._private_key.hex())

print("    ")
print("=============== BALANCE =======================")
print("wallet1 balance (ROPSTEN-ETH): " + str(w3.fromWei(w3.eth.get_balance(wallet1._address), 'ether')))
print("wallet2 balance (ROPSTEN-ETH): " + str(w3.fromWei(w3.eth.get_balance(wallet2._address), 'ether')))
```

w1-w2-eth-transaction.py
```python
#File Name: w1-w2-eth-transaction.py
#Author: Jon Sigman
#Date: September
#Description: This is a simple ropsten-eth testnet wallet implemented in 3 python files.

#
# WARNING: The publishing of private keys is a bad security practice.
# This is throw away demonstration code and thus we have published 
# private keys that contain no value and will not be re-used.
#
from web3 import Web3, HTTPProvider
import json
from hexbytes import HexBytes


embd_msg_flg = False

wallet2_address = '0x50aE98D2f642b398544e6EC7E6199062901a6657'

w3 = Web3(Web3.HTTPProvider("YOUR-API-HERE"))
print("    ")
print("=============== Network Status ================")
print("connected to ROPSTEN test network: " + str(w3.isConnected()))
print("    ")

print("=============== WALLET INFO ===================")
wallet1 = w3.eth.account.privateKeyToAccount('0xd8084de439024c75308cbbfe74e6258854f05dbee5377c911aff51524e67b098')
print("wallet1: address: " + wallet1._address)
print("wallet1: pirvate_key: " + wallet1._private_key.hex())

print("    ")
print("=============== BALANCE =======================")
print("wallet1 balance (ROPSTEN-ETH): " + str(w3.fromWei(w3.eth.get_balance(wallet1._address), 'ether')))

print("    ")
tx_amnt = input("Please choose the ammount of ROPSTEN-ETH to send to wallet 2: ")
tx_amnt = float(tx_amnt)
msg = input("Would you like to embed a message into the blockchain? (y/n): ")
if msg == 'y':
    embd_msg = input("Please type the message you would like to embed: ")
    embd_msg_flg = True
    embd_msg_org = embd_msg
    embd_msg = embd_msg.encode('utf-8')
    embd_msg = embd_msg.hex()
    print("Embeding the following data into the ROPSTEN-ETH blockchain:  " + embd_msg_org)
else:
    print ("Skipping embedded message")

print("    ")
nonce = w3.eth.getTransactionCount(wallet1._address)

if embd_msg_flg is True:
    tx = {
        'nonce': nonce,
        'to': wallet2_address,
        'value': w3.toWei(str(tx_amnt), 'ether'),
        'gas': 2000000,
        'gasPrice': w3.toWei('50', 'gwei'),
        'data': embd_msg
    }
    #sign tx
    signed_tx = w3.eth.account.sign_transaction(tx, wallet1._private_key)
    #send tx
    tx_hash = w3.eth.sendRawTransaction(signed_tx.rawTransaction)
    #get tx hash
    print("transaction hash: " + w3.toHex(tx_hash))
else:
    #build tx
    tx = {
        'nonce': nonce,
        'to': wallet2_address,
        'value': w3.toWei(str(tx_amnt), 'ether'),
        'gas': 2000000,
        'gasPrice': w3.toWei('50', 'gwei')
    }
    #sign tx
    signed_tx = w3.eth.account.sign_transaction(tx, wallet1._private_key)
    #send tx
    tx_hash = w3.eth.sendRawTransaction(signed_tx.rawTransaction)
    #get tx hash
    print(w3.toHex(tx_hash))
```

w2-w1-eth-transaction.py
```python
#File Name: w2-w1-eth-transaction.py
#Author: Jon Sigman
#Date: September
#Description: This is a simple ropsten-eth testnet wallet implemented in 3 python files.

#
# WARNING: The publishing of private keys is a bad security practice.
# This is throw away demonstration code and thus we have published 
# private keys that contain no value and will not be re-used.
#
from web3 import Web3, HTTPProvider
import json
from hexbytes import HexBytes


embd_msg_flg = False

wallet1_address = '0x877B641EC30618e820AcA6Ce3bf54BEd1cC42823'

w3 = Web3(Web3.HTTPProvider("YOUR-API-HERE"))
print("    ")
print("=============== Network Status ================")
print("connected to ROPSTEN test network: " + str(w3.isConnected()))
print("    ")

print("=============== WALLET INFO ===================")
wallet2 = w3.eth.account.privateKeyToAccount('0x03451a230c78e69276fa6f16f394a9477eb2abbb23d1ab45a91b73263e803f54')
print("wallet2: address: " + wallet2._address)
print("wallet2: pirvate_key: " + wallet2._private_key.hex())

print("    ")
print("=============== BALANCE =======================")
print("wallet1 balance (ROPSTEN-ETH): " + str(w3.fromWei(w3.eth.get_balance(wallet2._address), 'ether')))

print("    ")
tx_amnt = input("Please choose the ammount of ROPSTEN-ETH to send to wallet 2: ")
tx_amnt = float(tx_amnt)
msg = input("Would you like to embed a message into the blockchain? (y/n): ")
if msg == 'y':
    embd_msg = input("Please type the message you would like to embed: ")
    embd_msg_flg = True
    embd_msg_org = embd_msg
    embd_msg = embd_msg.encode('utf-8')
    embd_msg = embd_msg.hex()
    print("Embeding the following data into the ROPSTEN-ETH blockchain:  " + embd_msg_org)
else:
    print ("Skipping embedded message")

print("    ")
nonce = w3.eth.getTransactionCount(wallet2._address)

if embd_msg_flg is True:
    tx = {
        'nonce': nonce,
        'to': wallet1_address,
        'value': w3.toWei(str(tx_amnt), 'ether'),
        'gas': 2000000,
        'gasPrice': w3.toWei('50', 'gwei'),
        'data': embd_msg
    }
    #sign tx
    signed_tx = w3.eth.account.sign_transaction(tx, wallet2._private_key)
    #send tx
    tx_hash = w3.eth.sendRawTransaction(signed_tx.rawTransaction)
    #get tx hash
    print("transaction hash: " + w3.toHex(tx_hash))
else:
    #build tx
    tx = {
        'nonce': nonce,
        'to': wallet1_address,
        'value': w3.toWei(str(tx_amnt), 'ether'),
        'gas': 2000000,
        'gasPrice': w3.toWei('50', 'gwei')
    }
    #sign tx
    signed_tx = w3.eth.account.sign_transaction(tx, wallet2._private_key)
    #send tx
    tx_hash = w3.eth.sendRawTransaction(signed_tx.rawTransaction)
    #get tx hash
    print(w3.toHex(tx_hash))
```

</details>

<details>
### ECDSA Eliptic Curve Cryptography and Base58 encoding

message-signing-poc.py
```python
#!/usr/bin/python
#File Name: w2-w1-eth-transaction.py
#Author: Jon Sigman
#Date: September
#Description: This is proof of concept code to do base 58/64 encoding to
# reduce size of a fingerprint and to do ECC key generation, and ECDSA
# signature verification.

from cryptos import *
import crypto
import math
import base58
import base64
from Crypto.Hash import SHA256
from Crypto.PublicKey import ECC
from Crypto.Signature import DSS

def toBinary(a):
  l,m=[],[]
  for i in a:
    l.append(ord(i))
  for i in l:
    m.append(int(bin(i)[2:]))
  return m

print("======== Base 58 Size Reduction ======")
c = Bitcoin(testnet=True)
pri_key = sha256('Lets build a snowman! We can make him our best friend. We can make him tall or not so tall.')
pub_key = c.privtopub(pri_key)
pub_key_unencode = bytes.fromhex(pub_key)
b58_pub_key = base58.b58encode(pub_key_unencode)

print("pub_key: " + pub_key)
print("pub_key_unencode: ")
print(pub_key_unencode)
print("b58_pub_key: ")
print(b58_pub_key)
print("    ")
print("======== LENGTH =========")
print("pub_key length: " + str(len(pub_key)))
print("pub_key_unencode length: " + str(len(pub_key)))
print("b58_pub_key: " + str(len(b58_pub_key)))
print("    ")
print("========= ECC Test ===========")
ecc_pri_key = ECC.generate(curve='P-256')
f = open('myprivatekey.pem', 'wt')
f.write(ecc_pri_key.export_key(format='PEM'))
f.close()

f = open('myprivatekey.pem', 'rt')
ecc_pri_key = ECC.import_key(f.read())
ecc_pub_key = ECC.EccKey.public_key(ecc_pri_key)
print("ecc_pri_key: " + str(ecc_pri_key))
print("ecc_pub_key: " + str(ecc_pub_key))

msg = b'I approve the creation of a large snowman.'
msg_hash = SHA256.new(msg)
fake_msg_hash = SHA256.new(msg + b'This is some error')
print("===== message =======")
print(msg)

party_one = DSS.new(ecc_pri_key, 'fips-186-3')
signature = party_one.sign(msg_hash)
print("====== signature ========")
print(signature)

print("    ")
print("----------- VERIFICATION OF SIGNATURE ------------")
#This is a little confusing. party_two is using the ecc_pub_key from party 1 here 
party_two = DSS.new(ecc_pub_key, 'fips-186-3')
print("--authentic test: ")
try:
    party_two.verify(msg_hash, signature)
    print("This message is authentic!")
except ValueError:
    print("This message is not authentic.")
print("--unauthentic test:")
try:
    party_two.verify(fake_msg_hash, signature)
    print("This message is authentic!")
except ValueError:
    print("This message is not authentic.")

print("------------- convert to base 64 for size ------------")
print("signature: " + str(signature))
print("")
b64_signature = base64.b64encode(signature)
print("base64_signature: " + str(b64_signature))
decode = base64.b64decode(b64_signature)
print("base64_signature decoded: " + str(decode))
</details>
```

### Flask Web Server
<details>
Flask Server (app.py)

```python
from flask import Flask
from flask import request
import requests

#run this with "flask run -p 8080"
#access ar localhost:8080

app = Flask(__name__)

@app.route("/")
def index():
    page = '''
    <h2>Send a test to the other instance:</h2>
    <a href="http://localhost:8888/forward_to?port=8080&msg=TESTING123">http://localhost:8888/forward_to?port=8080&msg=TESTING123</a>
    <br>
    <h2>View this page's text file:</h2>
    <a href="http://localhost:8888/read">Click here</a>
    '''
    return page

@app.route("/forward_to")
def forward():
    portNum = request.args.get('port')
    msg = request.args.get('msg')
    requests.get(f'http://localhost:{portNum}/write?msg={msg}')
    return f'<p>Sent request to localhost:{portNum}/write?msg={msg}</p>'

@app.route("/write")
def write():
    with open("test.txt",'a') as fo:
        fo.write("\n" + request.args.get('msg'))
    return

@app.route("/read")
def read():
    with open("test.txt",'r') as fo:
        return fo.read()
```

Flask Client (app.py)
```python
from flask import Flask
from flask import request
import requests

#run this with "flask run -p 8080"
#access ar localhost:8080

app = Flask(__name__)

@app.route("/")
def index():
    page = '''
    <h2>Send a test to the other instance:</h2>
    <a href="http://localhost:8080/forward_to?port=8888&msg=TESTING123">http://localhost:8080/forward_to?port=8888&msg=TESTING123</a>
    <br>
    <h2>View this page's text file:</h2>
    <a href="http://localhost:8080/read">Click here</a>
    '''
    return page

@app.route("/forward_to")
def forward():
    portNum = request.args.get('port')
    msg = request.args.get('msg')
    requests.get(f'http://localhost:{portNum}/write?msg={msg}')
    return f'<p>Sent request to localhost:{portNum}/write?msg={msg}</p>'

@app.route("/write")
def write():
    with open("test.txt",'a') as fo:
        fo.write("\n" + request.args.get('msg'))
    return

@app.route("/read")
def read():
    with open("test.txt",'r') as fo:
        return fo.read()
</details>
```
### Receipt Generation
<details>
receipt.py

```python
import json
import uuid
import random

#Create random json receipt
def create_receipt():

    source_id = uuid.uuid4() #temp, will be a signed public key in the end
    target_id = uuid.uuid4() #temp, will be a public key in the end (optionally signed)
    claim_id = uuid.uuid4()

    temp = {
        "source": {
            "id": str(source_id)
        },
        "target": {
           "id": str(target_id)
        },
        "claim": random_claim(claim_id)
    }

    json_receipt = json.dumps(temp) #print this for unformatted json receipt
    loaded_receipt = json.loads(json_receipt)
    pretty_receipt = json.dumps(loaded_receipt, indent=2)

    print(pretty_receipt)

def random_claim(claim_id):
    type = random.choice(["Creation", "Modification", "Deletion"])
    choice = random.choice([1, 2])
    if type == "Deletion":
        temp = {
            "id": str(claim_id),
            "type": str(type),
            "category": None,
            "content": None
        }
    else:
        if choice == 1:
            category = "Review"
            content = random.choice(["Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi maximus felis quis dapibus pretium. Donec eget augue id leo mattis facilisis. Duis ut lacus ac orci mattis consectetur ac id tellus.", "Vivamus leo velit, condimentum eu nunc eget, lacinia ultricies urna. Integer semper, libero eu dignissim luctus, turpis lacus fringilla sapien, et porttitor diam nunc vitae nunc.", "Morbi aliquam elit eu urna accumsan ultricies. Phasellus non tellus eget magna pharetra vestibulum commodo eget est."])
        else:
            category = "Rating"
            content = random.choice([1, 2, 3, 4, 5])

        temp = {
            "id": str(claim_id),
            "type": str(type),
            "category": str(category),
            "content": str(content)
        }   

    return temp

create_receipt()

```
</details>