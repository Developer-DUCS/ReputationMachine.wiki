## 3rd Party App Architecture
![appArch](https://i.imgur.com/Daul0eg.png)

## Flask API
![image](https://user-images.githubusercontent.com/60147088/216861068-bf3f0a0f-0f13-4a48-8975-123e6d0aa239.png)

## SQLite Database
![image](https://user-images.githubusercontent.com/60147088/216861222-706aefb3-532b-4e1f-963d-107398f6165f.png)

## Server Startup Documentation
```
-------------------------------------------------------------------------------------------------
| Bitcoin Testnet Startup/Shutdown Methods and Procedures                                       |
-------------------------------------------------------------------------------------------------

Author: Jon Sigman
Email: jsigman@drury.edu
Date: 10/27/22
For: Reputation Machine Senior Project



-------------------------------------------------------------------------------------------------
| REVISION: 1.0 - Last Modified: 10/27/22                                                       |
-------------------------------------------------------------------------------------------------

# Please note that by default the bitcoin client installs the blockchain
# data in the users /home/user/.bitcoin directory. I have moved this
# data to the /opt/rep_mac/blockchain_data/.bitcoin directory and 
# replaced the original .bitcoin directory in /home/user/ with a 
# symbolic link to the new directory location.



-------------------------------------------------------------------------------------------------
| To gracefully stop the bitcoin processes:                                                     |
-------------------------------------------------------------------------------------------------

1. Please don't kill -9 unless there are no other options.
2. ps -aux | grep bitcoind

output:

ubuntu@ip-172-31-17-83:~$ ps -aux | grep bitcoind
ubuntu     64019 86.1 59.2 3534068 2329224 ?     Ssl  20:15   1:01 bitcoind --testnet -daemon
ubuntu     64043  0.2  1.1 955972 46596 ?        Ssl  20:16   0:00 bitcoind -regtest -daemon=1
ubuntu     64060  0.0  0.0   6420  1696 pts/6    S+   20:16   0:00 grep --color=auto bitcoind
ubuntu@ip-172-31-17-83:~$ 

Here we can see that pid 64019 is the process for the bitcoin test network and pid 64043 is
the process for the bitcoin testnet fullnode. Both will need to be shutdown.

3. Shutdown the full node service first with the following command:

bitcoin-cli -regtest stop

output:

ubuntu@ip-172-31-17-83:~$ bitcoin-cli -regtest stop
Bitcoin Core stopping

4. Shutdown the testnet network daemon next with the command:

bitcoin-cli -testnet stop

output:

ubuntu@ip-172-31-17-83:~$ bitcoin-cli -testnet stop
Bitcoin Core stopping

5. All background daemons have now been gracefully shut down. If issues are encountered you
can use kill <pid> or pkill <pid>. My preference is to use kill -1 nd slowly progress to kill -9
only as a last resort to prevent corruption from ungraceful shutdowns.



-------------------------------------------------------------------------------------------------
| To start the bitcoin full node:                                                               |
-------------------------------------------------------------------------------------------------

1. sudo su - ubuntu

This command switches user to the ubuntu user but preserves the original users environment variables.
However, this command does place the new usuer automatically in their own home directory.

output:

jon@ip-172-31-17-83:/opt/rep_mac/blockchain_data/.bitcoin$ pwd
/opt/rep_mac/blockchain_data/.bitcoin
jon@ip-172-31-17-83:/opt/rep_mac/blockchain_data/.bitcoin$ sudo su - ubuntu
ubuntu@ip-172-31-17-83:~$ pwd
/home/ubuntu

2. Start the testnet network daemon with the command: 

bitcoind --testnet -daemon

output:

ubuntu@ip-172-31-17-83:~$ bitcoind --testnet -daemon
Bitcoin Core starting

3, Start the testnet full node instance with the command:

bitcoind -regtest -daemon=1

output:

ubuntu@ip-172-31-17-83:~$ bitcoind -regtest -daemon=1
Bitcoin Core starting

4. Ensure that the service is syncing the blockchain by running:

bitcoin-cli -testnet getblockchaininfo

output:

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

Pay attention to the blocks value and make sure it matches the current bitcoing testnet
block height located at https://blockstream.info/testnet/
```
