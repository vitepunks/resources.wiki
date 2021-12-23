Welcome to the wiki of VitePunks - the very first NFT collection on the [Vite](https://vite.org/) chain!

## What is Quota?
On the Vite blockchain, users do not purchase the gas required for a transaction by paying a fee, but acquire the computing resource through a quota-based model. Required quota for sending a transaction = the basic quota (request) + quota (the attached text data), quota required to accept a transaction = the basic quota (response). This quota-based resource configuration protocol allows users to obtain higher resource quotas in two ways: Locking VITE to obtain quota and running PoW.

## Locking for quota
On the Vite blockchain, the user can lock VITE to obtain a certain amount of quota. The minimum locking amount is 134 VITE, and there is no maximum; meanwhile, Vite also supports locking for others. In this case, user A can lock a number of VITE coins and assign another user B as the quota beneficiary. The VITE coins will be sent to the built-in smart contract other than the another user, and only the user who submitted the lock is able to withdraw.

The same applies to smart contracts, they need quota to run on the Vite blockchain. If you encountered the message `Contract quota is recharging...` you can help by navigating to [https://x.vite.net](https://x.vite.net/walletQuota) and by following the steps below:

1. Enter the VitePunks smart contract address `vite_fd06f4ef9a32fcabcdcae1857c1cab18b496ef1eafd1b4edc1`
2. Enter the VITE amount you would like to lock (e.g. 5000)
3. Hit the `Submit To Lock` button
4. Confirm the transaction with Vite Wallet App on your smartphone

![Locking for quota](https://github.com/vitepunks/resources/raw/master/images/quota.png)

After approximately 3 days you will be able to withdraw the exact same VITE amount again. Thank you for helping out!

## What is PoW?
Proof of Work (PoW), is a protocol to confirm that you have done a certain amount of work, and is also an economic measure to deter DDoS attacks and other service abuse. It requires the initiator to conduct a certain amount of computing, which means that it may take some time for the computer. On the Vite blockchain, users can obtain a free quota by running the PoW, and also can send a transaction without any annotated information through obtained quota.
