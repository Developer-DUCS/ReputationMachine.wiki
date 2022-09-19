A collection of our research into reputation systems and blockchain technologies.

## Table of Contents
1. [Glossary](#glossary)
2. [Overview of Reputation Systems](#overview-of-reputation-systems)
3. [Technical Analysis](#technical-analysis)

## Glossary
### General Terms
* Reputation- Information used to make a value judgement about an object or person.
* Karma- The reputation(s) for a user.
* Reputation System- A reputation system is a set of one or more interacting reputation
models. Created in order to build trust through reputation.
* Reputation framework- The execution environment for the reputation system.
* Value Judgements- a value judgement is a takeaway from a reputation statement or a
collection of reputation statements.
* (Reputable) Entities- People or things capable of accruing reputation. Can be either a source or a target of reputational claims. Must always have a unique identifier and is often a database key from an external database.
* Reputation Statements (Claims)- A source implicitly or explicitly makes a claim about a
target.

    * Implicit- Actions taken in relation to an entity.
    * Explicit- Asserted claims regarding an entity.
    * Source- The entity that has made a reputation claim(statement). Sources can comprise
of a variety of sources (users, other reputation models, logs, filters, page scrapers, third-party feeds, recommendation engines, and other reputation roll-ups).
        * User (Source)- A user represents a single person’s interaction with a reputation
system. Formal entities, have reputations for which they are the source of or in which they are the target.
        * Aggregate Source- Reputation systems are about collecting and aggregating multiple reputation statements. The reputation statements that hold these collected claims are known as roll-ups and use the special identifier of the aggregate source.

            ![image](https://user-images.githubusercontent.com/60157369/190937434-1fff78fd-8d1f-48f3-9ccf-8e173695d133.png)

    * Target- Any entity that is the target of reputation claims. Can be any reputable
entity such as users, products, locations, companies, even IP addresses. Even other reputation statements can be reputable entities if reputation claims are made about them.
            * User (Target)- when a user is the reputable entity of a claim, it is known as karma.
    * Claim- The value that the source assigned to the target in the reputation
statement.
        * (Claim) Type- Is the claim a quantitative or qualitative claim and how should it
be interpreted and the process used to interpret and present this data.
        * Quantitative (Claim)- Numeric or quantitative scores are what most
people think of as reputation. Ex. Letter grades, stars, percentages.
        * Qualitative (Claim)- Any reputation information that can’t be readily
parsed by software. Ex. Text reviews, videos, photos.	
Raw score- the score is stored in raw form—as the source created it. Keeping the original value over the normalized value to maintain precision of score.
        * Normalized score- Quantitative scores should be converted to a normalized score to make them easier to compare to each other. Makes it easier to determine the support of your reputation.
* Reputation Model- A reputation model describes all of the reputation statement, events, and processes for a particular context. Usually, a model focuses on a single type of reputable entity.
* Reputation Context- Relevant category for a specific reputation. Someone might be a good mechanic but give terrible stock trading advice.
* Reputation message- information supplied to a reputation process for some sort of computation action. Ex. averaging of stars.
* Reputation process- Using the reputation message, these processes normalize, transform, store, and decide how to route new messages, or, most often, calculate a value.
* Stored Reputation Value- simply, the value that is stored and increased/decreased when a successful reputation statement is made.
* Roll-up- any aggregated reputation score that incorporates multiple inputs over time or from multiple processes. Ex. simple average and simple accumulator.
* Local Reputation- Reputation generated solely through local interactions. Ex. someone
who is known to not take care of personal hygiene, a good neighborhood food joint that gives discounts to regular customers.
* Global Reputation- When strangers who do not have access to local reputation contexts
and need to make decisions regarding a reputable entity. Reputation aggregated in broader contexts. Ex. credit score.
* Positive Reputations- Represent the relative value of an entity or user (relevance,
popularity, even quality).
* Negative Reputations- Identify undesirable content and users for further action.
* Cost Reduction- Used primarily to police entities with negative reputations, is an
automated process usually to preserve the value of a reputation system.
* Virtuous Circle-

![image](https://user-images.githubusercontent.com/60157369/190938778-ef29f1e0-cd72-47e5-a689-2577a84d1f7a.png)

### An Economic Approach
* Sharing Economy- An economic system in which assets or services are shared between private individuals (peer-to-peer). Typically involves some type of online platform that connects buyers and sellers.
* Reputation Banks- Stylistically, the concept of building reputation through one system and carrying it to another system. Allows for maintenance of reputation capital across a variety of services.
* Reputation Capital- The quantitative measure of some entity’s reputational value in some context, such as a community or a marketplace.

### Reputation Systems: Modern Challenges
* Scale- how to manage—and present—an overwhelming inflow of user contributions.
* Quality- How to distinguish good from bad.
* Engagement- How to reward contributors in a way that keeps them coming back.
* Moderation- How to stamp out the worst stuff quickly and efficiently

## Overview of Reputation Systems
### Background
In the pre-internet era, reputations were built over time by interacting with members of a community. Over multiple interactions someone would be able to  determine what a person was like, the degree to which you could trust them, and other important attributes about that person. As you continued to interact, both parties would form opinions of the other and these opinions would dictate future interactions.

When online, we interact with many entities. These entities may be other users, the content they produce, online retailers, etc. We may only interact with these entities once. You may only buy one product from a seller, respond to one post from a user, or view a webpage once. Given the nature of how we interact online, we do not have the interaction history we have with people in real life. So, on our own, we do not have the information we need to determine if someone online is reputable or if we should trust them. To combat this issue, many sites employ a reputation system. A reputation system is a system that is used to collect, distribute, and aggregate feedback. 

### Reputation System Basics
#### A good reputation system requires three basic properties. 
1. Entities are long lived - For a reputation system to succeed, the entities involved need to have a long lifespan. Without a long lifespan, there is not ample time for a suitable reputation to be built for the entity. 
2. Feedback about current actions are captured and distributed in the future - This is the core of the reputation machine. Data has to be collected about what entities are doing right now. This data is distributed to other entities later. 
3. Feedback guides future decisions - When feedback is distributed, that information has to be used to guide current interactions. If the feedback is not used to guide future interactions, the data is not being used for it's intended purpose. The essence of this is seen in the virtuous cycle, which is shown in the glossary above. 

#### Three steps in a reputation system
1. Eliciting Feedback - For a system to succeed, you have to collect feedback. Users have to be incentivized to give feedback, and must give accurate and reliable feedback. Feedback may take many forms. It can be a quantitative score, such as any numeric score that is assigned to a property or it may be qualitative, such as a text review.  
2. Distributing Feedback - After getting feedback, you have to distribute this feedback for others to see. When distributing reputation information, it is important to make sure an entity's reputation stays tied to that entity. A major flaw of many reputation systems is that an entity may be able to create a new account and erase all previous reputation data. It is also important to note that reputation data is not, and should not, be portable between sites and other reputation scopes. Reputation information is only valid in the environment that it was collected.
3. Aggregating Feedback - When displaying feedback information, it is important to display aggregated data. This includes averages, summations, or any other form of combining data into one score that can be ingested by another entity quickly. For most applications, a list of raw reputation data will not work well. Many users will not be able to use that information effectively. It will also take a lot of work to look through the data making the information less accessible. However, these aggregated scores will lose some information contained in the raw data. It is important to consider what information is lost and how this may affect the data you are displaying. 

#### What is a reputation statement?
A reputation statement is anything that claims a fact or opinion about another entity's reputation. The three main components of a reputation statement are the source, the claim, and the target. The source is what is making the reputation claim. The source may be another entity asserting something about the reputation of another or it may be an automated system that is tracking information and making a reputation statement based on that information. The claim is what is being said about an entity's reputation. The claim is what will have an impact on an entities reputation. This claim will be distributed as outlined in the previous section. The target is the entity that the claim is about. When designing a reputation system it is important to remember that all reputation statements should be in the form "A source makes a claim about a target."

#### Two Types of Reputation
1. Positive Reputation -  Positive reputation identifies the relative value of an entity. Positive reputation is used to track the relevance, popularity, or quality of an entity, and is used to promote or feature the best content. 
2. Negative Reputation - Negative reputation is used to track the bad behavior of entities. Bad behavior may include things such as terms of service (TOS) violations or creating offensive or inappropriate content. Negative reputation is used to identify and remediate the issues related to the source of the negative reputation.

#### Common Reputation Systems
Below is a list of some of the most common reputation systems. These systems may be combined to create more complex and robust systems. In the following explanations, many references to social media and user generated content are used to illustrate how the system works. However, many of these systems will have applications outside of the scope of social media and user generated content. 
* Favorite and flags - The favorites and flags reputation system is used to identify exceptionally good or exceptionally bad content. A few common favorites and flags systems are listed below.
    * Vote to promote - Vote to promote is a system that has entities vote to identify what content is good and bad. One example of this system is something like that used on Facebook or Instagram, where only a positive reaction is available. Another example is a System like YouTube or Reddit, where entities are able to give either a positive or negative vote. 
    * Favorites - To measure what content users like, many sites have ability to save or favorite content. The site can track what content is being saved most and can use that information to promote the content that users like most. For example, a cooking site may let you save a recipe to view later. The website would be able to see which recipes are being saved more frequently and could use that information to promote more popular recipes.
    * Report Abuse - Reporting abuse is a negative reputation system that is used to mark content as inappropriate or against a site's terms of service. In this system, users are able to flag inappropriate content to be reviewed. This content may be reviewed by a human moderator or automatically removed. Users who repeatedly have their content flagged as inappropriate may have there account reprimanded in some way. This system is implemented on many social media platforms including Instagram and Snapchat where you are able to report inappropriate users or content.
* This or That Voting - In this or that voting, users are asked to select the most fitting description from a set list of options. BuzzFeed is a notable platform that uses this or that voting. At the bottom of an article, users are asked to choose "LOL", "WIN", "CUTE", "WTF", "FAIL", "OMG", "❤️", or "💔". This can give other users an idea of what to expect from an article.
* Ratings - Ratings are quantitative information about the quality of an entity. This may take the form of giving an entity a certain number of stars, a percentage, or any other way of collecting quantitative information. Many ecommerce sites, such as Amazon, collect ratings by having users rate a product by assigning a certain number of stars to that product. 
* Reviews - Reviews are blocks of text where users are invited to share their opinion about another entity. Reviews offer a place for users to say whatever they may like and are used to gain specific, qualitative data about an entity's reputation. Reviews are often used alongside ratings. Again, they are often used on ecommerce sites, such as Amazon, where buyers are invited to tell other users about their experience with a seller. 
* Points - Points are used to track entity interactions across a site. For instance, a site may keep track of the actions users take on their site. To do this, they assign a certain number of points to each action that impacts reputation. This is tracked and is added to a score associated with a user's account. This score may or may not be visible to other users. If it is visible, other users can see how reputable your account is. If it is not visible, a site may use this information to promote users with more points. 
* Karma - Karma is used as way to track the overall reputation of an entity. Karma is very similar to the points method mentioned above. There are several forms of karma that are discussed in more detail below.
    * Participation Karma - Participation karma is identical to the points system described above with one notable difference: some actions may have a negative score. These points are accumulated over time and users may gain or lose points based on the actions they take.
    * Quality Karma - Quality karma is used to track the quality of content a user produces. Other users are able to give points for content that they think is good or may be able to subtract karma for content they think is subpar. Reddit is a good example of quality karma. Users on Reddit are able to upvote or downvote other user's posts and this is reflected in the user's karma going up or down. (Note: Reddit's karma system does not have a one-to-one correlation between the number of upvotes and downvotes and how much karma the user gains or loses. However, upvotes result in an increase in user karma and downvotes result in a decrease of user karma.)
    * Robust Karma - Robust karma combines both participation karma and quality karma. This means that the users with the highest karma are both active in the community and produce quality content.
    * Reputation Decay - This isn't strictly a reputation system but, is a way of dealing with reputation scores. In some systems, you may want to have recent activity impact an entities reputation score more. If this is the case, all sources of reputation must be saved in depth and more recent activity can be weighted more heavily. Older sources of reputation may also be completely dropped from an entities reputation meaning that an entities reputation may decay to zero without having new sources of reputation. 

## Technical Analysis
* Language
* Libraries
* Underlying Technologies
* Architectural Considerations

### Language
Given the research nature of the RM project, there is a great deal of information to absorb on the nature of reputation systems and the inner workings of block-chains, it makes sense to focus on technologies and languages our team is already comfortable with using. Python is widely supported by cryptographic and general purpose libraries, and seems to be an ideal choice due to its wide use in blockchain and academic applications. It is a language we are comfortable using and presents one less obstacle to the goals of the project. For these reasons, at least the initial versions, of the RM will be built using the latest versions of Python 3.

### Libraries
Two libraries were examined in greater detail. Bit, which is a python library to interact, construct and publish bitcoin transactions and Web3 which has a similar function but works on the Ethereum network. As a proof of concept, both libraries were used to create wallets, each capable of sending transactions to and each other, which could encoding data strings directly into the underlying block-chains. While not an exhaustive search of all libraries capable of performing these functions, they do appear to be well supported and commonly used libraries capable of helping us make underlying choices about the block-chains to be used.

Bit is a simple library. It presented no major hurdles to the development of our proof of concept wallets. Bitcoins OP-RETURN feature enables us to send 40bytes of data across any single transaction and the library takes longer data and automatically splits them across multiple transactions. Bit provides functionality to use trusted third party API’s from different providers, such as Blockstream and Blockchain.info amongst others. It also appears to support a direct connection to our own privately controlled btc node. However, at this time it does not provide trust-less access to the network, without control over your own full node, in the same way that an SPV (Simple Payment Verification) system does. Instead bit requires trust in the provider of the API service to behave honestly. This will require a technological solution to do in a trustless manner.

Web3 is a popular library for doing the same basic functions as Bit but on the Ethereum network. This library is more complicated and appears to be more fully featured as well. To use the library it required the establishment of API services to interact with the Ethereum network. This was completed for free through a website known as infura.io. However, once setup it becomes relatively easy to work with and interchange in-between test networks such as ROPSTEN and RINKEBY. Ethereum provides a great deal of choice when it comes to the world of test-networks and our original attempts to use the RINKEBY network revealed some substantial differences from the main-net. An easy switch to ROPSTEN provided us with a test-network that had substantially lower transaction fees at the cost of more exposure to denial of service attacks. The only major hurdles which were encountered in using Web3 was the previously discussed issue of transaction cost on one of their test networks and some issues surrounding encoding of string data in hexadecimal format. Once debugged I found this library to be easy to use and a good potential choice.

### Underlying Technologies
Using these two libraries, our experience implementing a simple proof of concept wallets has left us with some valuable insight into the underlying technologies of Bitcoin and Ethereum. A simple cost-benefit analysis was accomplished via the use of pro’s and cons but the weighting of each pro and con seemed unequal. The largest takeaway from this work was two fold. Firstly, Bitcoin is simple for a block-chain. It’s intended purpose is digital currency and its scalability trade-offs have produced a network which lacks much of the complexity found in Ethereum. One example of this complexity is the use of a second token, gas, required to execute smart contracts. The other consideration is that Ethereum is potentially less stable. Ethereum has just completed a major transition of their core consensus protocol from proof of work to proof of stake. With that change comes an unavoidable amount of risk that we need to consider. While it looks like it has successfully been migrated to proof of stake this week, the possibility of issues persists using an interesting and innovative consensus mechanism which has never been tested at scale. The second stability concern is that fast average confirmation time. Fast confirmation times mean lots of fork events that are resolved by longest chain races in the network. The end result is that its more likely that a transaction is submitted to the network and forked straight off of it and a proportionally greater deal of effort is required to ensure things hashed into the chain remain for the first few confirmations.

Since the goal of this project is to build a reputation system a decision was made to pursue the use of the Bitcoin test net and the Bit library to build upon. However, one of the goals of this project is to build a system which can, via a little effort be generalized enough to be implemented on top of any base layer blockchain or second layer scaling solution such as Lightning Network.

### Architectural Consideration
As discussed in the last section, one of the major goals of this project is to build RM in such a fashion that it is independent of the specifics of base layer block-chains. Our goal is to use the trust and immutability characteristics of the base layer as a service that can be provided to higher layered services such as RM. The use of a physical abstraction layer (PAL) , which in this case is responsible for interacting with base layer technical specifics, is a well known software engineering practice to solve this problem. The creation of a PAL to interact with the block-chain and provide these services to RM will be one of our first technical challenges. This means that the next major hurdle will be the development of the capacity to read block information from the bitcoin test network using Python 3 and the Bit library.

### Proof of Concept Code (BTC)

btc-t-balance.py
```python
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

### Proof of Concept Code (ETH)

eth-t-balance.py
```python
#
# WARNING: The publishing of private keys is a bad security practice.
# This is throw away demonstration code and thus we have published 
# private keys that contain no value and will not be re-used.
#
from web3 import Web3, HTTPProvider
import json
from hexbytes import HexBytes

w3 = Web3(Web3.HTTPProvider("https://ropsten.infura.io/v3/ba5d0638fa51460186b0516f58bb11da"))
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

w3 = Web3(Web3.HTTPProvider("https://ropsten.infura.io/v3/ba5d0638fa51460186b0516f58bb11da"))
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

w3 = Web3(Web3.HTTPProvider("https://ropsten.infura.io/v3/ba5d0638fa51460186b0516f58bb11da"))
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