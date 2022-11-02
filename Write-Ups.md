<details>
<summary><font size="7">Technical Analysis</font></summary>

# Technical Analysis
- language
- libraries
- underlying technologies
- architectural considerations

## Language
Given the research nature of the RM project, there is a great deal of information to absorb on the nature of reputation systems and the inner workings of block-chains, it makes sense to focus on technologies and languages our team is already comfortable with using. Python is widely supported by cryptographic and general-purpose libraries and seems to be an ideal choice due to its wide use in blockchain and academic applications. It is a language we are comfortable using and presents one less obstacle to the goals of the project. For these reasons, at least the initial versions, of the RM will be built using the latest versions of Python 3.

## Libraries
Two libraries were examined in greater detail. Bit, which is a python library to interact, construct and publish bitcoin transactions and Web3 which has a similar function but works on the Ethereum network. As a proof of concept, both libraries were used to create wallets, each capable of sending transactions to and each other, which could encoding data strings directly into the underlying block-chains. While not an exhaustive search of all libraries capable of performing these functions, they do appear to be well supported and commonly used libraries capable of helping us make underlying choices about the block-chains to be used.

Bit is a simple library. It presented no major hurdles to the development of our proof of concept wallets. Bitcoins OP-RETURN feature enables us to send 40bytes of data across any single transaction and the library takes longer data and automatically splits them across multiple transactions. Bit provides functionality to use trusted third party API’s from different providers, such as Blockstream and Blockchain.info amongst others. It also appears to support a direct connection to our own privately controlled btc node. However, at this time it does not provide trust-less access to the network, without control over your own full node, in the same way that an SPV (Simple Payment Verification) system does. Instead bit requires trust in the provider of the API service to behave honestly. This will require a technological solution to do in a trustless manner.

Web3 is a popular library for doing the same basic functions as Bit but on the Ethereum network. This library is more complicated and appears to be more fully featured as well. To use the library it required the establishment of API services to interact with the Ethereum network. This was completed for free through a website known as infura.io. However, once setup it becomes relatively easy to work with and interchange in-between test networks such as ROPSTEN and RINKEBY. Ethereum provides a great deal of choice when it comes to the world of test-networks and our original attempts to use the RINKEBY network revealed some substantial differences from the main-net. An easy switch to ROPSTEN provided us with a test-network that had substantially lower transaction fees at the cost of more exposure to denial of service attacks. The only major hurdles which were encountered in using Web3 was the previously discussed issue of transaction cost on one of their test networks and some issues surrounding encoding of string data in hexadecimal format. Once debugged I found this library to be easy to use and a good potential choice.

## Underlying technologies
Using these two libraries, our experience implementing a simple proof of concept wallets has left us with some valuable insight into the underlying technologies of Bitcoin and Ethereum. A simple cost-benefit analysis was accomplished via the use of pro’s and cons but the weighting of each pro and con seemed unequal. The largest takeaway from this work was two fold. Firstly, Bitcoin is simple for a block-chain. It’s intended purpose is digital currency and its scalability trade-offs have produced a network which lacks much of the complexity found in Etherum. One example of this complexity is the use of a second token, gas, required to execute smart contracts. The other consideration is that Ethereum is potentially less stable. Ethereum has just completed a major transition of their core consensus protocol from proof of work to proof of stake. With that change comes an unavoidable amount of risk that we need to consider. While it looks like it has successfully been migrated to proof of stake this week, the possibility of issues persists using an interesting and innovative consensus mechanism which has never been tested at scale. The second stability concern is that fast average confirmation time. Fast confirmation times mean lots of fork events that are resolved by longest chain races in the network. The end result is that its more likely that a transaction is submitted to the network and forked straight off of it and a proportionally greater deal of effort is required to ensure things hashed into the chain remain for the first few confirmations.

Since the goal of this project is to build a reputation system a decision was made to pursue the use of the Bitcoin test net and the Bit library to build upon. However, one of the goals of this project is to build a system which can, via a little effort be generalized enough to be implemented on top of any base layer blockchain or second layer scaling solution such as Lightning Network.

## Architectural Considerations
As discussed in the last section, one of the major goals of this project is to build RM in such a fashion that it is independent of the specifics of base layer block-chains. Our goal is to use the trust and immutability characteristics of the base layer as a service that can be provided to higher layered services such as RM. The use of a physical abstraction layer (PAL) , which in this case is responsible for interacting with base layer technical specifics, is a well known software engineering practice to solve this problem. The creation of a PAL to interact with the block-chain and provide these services to RM will be one of our first technical challenges. This means that the next major hurdle will be the development of the capacity to read block information from the bitcoin test network using Python 3 and the Bit library.
</details>

<details>
<summary><font size="7">Ethereum Dapp Write-Up</font></summary>

# Ethereum- An Applied Look
In terms of widely used blockchain technology, Ethereum stands as the only currently available major competitor to the Bitcoin network. Here is a broad overview of the Ethereum system and the tools it offers for people who desire to build decentralized applications on their blockchain. As part of our project, our goal is to build a pluggable network that can be applied to any blockchain, hopefully the write-up can provide some interesting applications that can help when plugging into the Ethereum blockchain.

## Ethereum- Broad Overview
Ethereum is a decentralized blockchain platform that establishes a peer-to-peer network for the purposes of executing and verifying application code securely, named smart contracts. These smart contracts serve the purpose of allowing network participants to transact with one another without a trusted central authority. Much like bitcoin, transaction records are immutable, verifiable, and are distributed across the network securely giving participants in the network visibility and ownership into the transaction data. The only way to send and receive such transactions is through a user created Ethereum account. A sender must sign their transactions and, much like bitcoin, use Ether (Ethereum’s crypto) as a transaction fee.

## Proof-of-Stake vs. Proof-of-Work
As of September 2022, Ethereum has shifted from a Proof-of-Work (PoW) to a Proof-of-Stake (PoS) consensus mechanism for processing transactions and creating new blocks in the underlying blockchain. Proof-of-Work utilizes complex problems for miners to solve using high-powered devices. It involves a race to see who can solve the problem for a new block via trial and error with the winner being able to post their block to the blockchain, receiving a transaction fee in compensation. The upside is for a bad actor to gain control of what is added to the blockchain (thus gain control of the monetary value of the cryptocurrency attached) they have to gain control over 51% of the network’s computational power, a remarkably difficult task. The downside is the resource cost, as the network grows so to does the transaction times and the energy costs. A major criticism of this model is the environmental impact and the ever-rising transaction fees needed to keep blocks propagating. Proof-of-Stake on the other hand functions as a sort of investment system. Miners put forwards a stake (composing of the coin in question) and once they verify the block they receive their stake alongside a transaction fee. If they fail to verify the block, or engage in dishonest practices, they lose their stake. This method lowers the energy usage and the environmental impact while addressing the scalability concerns of a PoW implementation. The downside is that it requires intensive investment upfront and brings up concerns of the richest users having control over the validation process.

## Ethereum- Dapp Tools
Ethereum currently dominates the field of decentralized application development because unlike Bitcoin, Ethereum actively encourages dapp development. To build a dapp on Ethereum, you would use a frontend user application combined with a smart contract.
Smart contracts are programmed in a smart contract programming language (Solidity, Vyper, etc.) and run on the Ethereum blockchain. It is a collection of code and data that reside on a specific address on the Ethereum blockchain. They are a type of Ethereum account that can send and receive transaction, but they are not controlled by a user. Instead, they are deployed to the network and run as programmed. A user can submit a transaction to a smart contract that will execute a function defined on the smart contract. These contracts cannot be deleted by default and interactions with them are irreversible.

Now smart contracts themselves are run on the EVM (Ethereum Virtual Machine) for the most part. The EVM runs atop the Ethereum network and acts as the runtime environment for smart contracts. As stated in the EVM docs on Ethereum.org, “The EVM’s physical instantiation can’t be described in the same way that one might point to a cloud or an ocean wave, but it does exist as one single entity maintained by thousands of connected computers running an Ethereum client. The Ethereum protocol itself exists solely for the purpose of keeping the continuous, uninterrupted, and immutable operation of this special state machine. It's the environment in which all Ethereum accounts and smart contracts live. At any given block in the chain, Ethereum has one and only one 'canonical' state, and the EVM is what defines the rules for computing a new valid state from block to block”

## Conclusion
Ethereum offers much more for users seeking to build a decentralized application when compared to Bitcoin. Unfortunately, these additional tools come at a cost much greater than Bitcoin (speaking in terms of transaction fees). While useful for a full-scale application, a proof of concept would not need to make full use of these tools ending with them being simply bloat on a bare-bones application. Outside of technical applications, the Ethereum blockchain has had some recent changes (PoW to PoS) that make current development on the chain undesirable. 
</details>

<details>
<summary><font size="7">Bitcoin Testnet Startup/Shutdown Methods and Procedures</font></summary>

# Bitcoin Testnet Startup/Shutdown Methods and Procedures
Author: Jon Sigman
Email: jsigman@drury.edu
Date: 10/27/22
For: Reputation Machine Senior Project

REVISION: 1.0 - Last Modified: 10/27/22 

Please note that by default the bitcoin client installs the blockchain
data in the users /home/user/.bitcoin directory. I have moved this
data to the /opt/rep_mac/blockchain_data/.bitcoin directory and 
replaced the original .bitcoin directory in /home/user/ with a 
symbolic link to the new directory location.

## To gracefully stop the bitcoin processes:

1. Please don't kill -9 unless there are no other options.
2. ps -aux | grep bitcoind

    output:
```
    ubuntu@ip-172-31-17-83:\~$ ps -aux | grep bitcoind
    ubuntu     64019 86.1 59.2 3534068 2329224 ?     Ssl  20:15   1:01 bitcoind --testnet -daemon
    ubuntu     64043  0.2  1.1 955972 46596 ?        Ssl  20:16   0:00 bitcoind -regtest -daemon=1
    ubuntu     64060  0.0  0.0   6420  1696 pts/6    S+   20:16   0:00 grep --color=auto bitcoind
    ubuntu@ip-172-31-17-83:~$ 
```
    Note: Here we can see that pid 64019 is the process for the bitcoin test network and pid 64043 is
    the process for the bitcoin testnet fullnode. Both will need to be shutdown.

3. Shutdown the full node service first with the following command:

    bitcoin-cli -regtest stop

    output:
```
    ubuntu@ip-172-31-17-83:~$ bitcoin-cli -regtest stop
    Bitcoin Core stopping
```
4. Shutdown the testnet network daemon next with the command:

    bitcoin-cli -testnet stop

    output:
```
    ubuntu@ip-172-31-17-83:~$ bitcoin-cli -testnet stop
    Bitcoin Core stopping
```

5. All background daemons have now been gracefully shut down. If issues are encountered you
    can use kill <pid> or pkill <pid>. My preference is to use kill -1 nd slowly progress to kill -9
    only as a last resort to prevent corruption from ungraceful shutdowns.

## To start the bitcoin full node:

1. sudo su - ubuntu

    This command switches user to the ubuntu user but preserves the original users environment variables.
    However, this command does place the new usuer automatically in their own home directory.

    output:
```
    jon@ip-172-31-17-83:/opt/rep_mac/blockchain_data/.bitcoin$ pwd
    /opt/rep_mac/blockchain_data/.bitcoin
    jon@ip-172-31-17-83:/opt/rep_mac/blockchain_data/.bitcoin$ sudo su - ubuntu
    ubuntu@ip-172-31-17-83:~$ pwd
    /home/ubuntu
```
2. Start the testnet network daemon with the command: 

    bitcoind --testnet -daemon

    output:
```
    ubuntu@ip-172-31-17-83:~$ bitcoind --testnet -daemon
    Bitcoin Core starting
```
3. Start the testnet full node instance with the command:

    bitcoind -regtest -daemon=1

    output:
```
    ubuntu@ip-172-31-17-83:~$ bitcoind -regtest -daemon=1
    Bitcoin Core starting
```
4. Ensure that the service is syncing the blockchain by running:

   bitcoin-cli -testnet getblockchaininfo

   output:
```
   ubuntu@ip-172-31-17-83:~$ bitcoin-cli -testnet getblockchaininfo
   {
      "chain": "test",
      "blocks": 2378397,
      "headers": 2378397,
      "bestblockhash": "00000000000000200fe88faf594b0abd10458de0e684341d6140610b8f61e52f",
      "difficulty": 67108864,
      "time": 1666902522,
      "mediantime": 1666898533,
      "verificationprogress": 0.9999996406685003,
      "initialblockdownload": false,
      "chainwork": "0000000000000000000000000000000000000000000007e51b25a77d15ebd376",
      "size_on_disk": 31485530003,
      "pruned": false,
      "warnings": "Unknown new rules activated (versionbit 28)"
    }
```
Pay attention to the blocks value and make sure it matches the current bitcoing testnet
block height located at https://blockstream.info/testnet/
</details>

