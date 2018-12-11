## Mile Shell Commands

* [Help](#help)
* [Settings](#settings)
* [Node Wallet](#node-wallet)
* [Local Wallet](#local-wallet)
* [Blockchain Operations](#blockchain-operations)
* [Blockchain Transactions](#blockchain-transactions)


### Help

To see Mile Shell help commands type: 

```
help
```

Output:

```
| N: | Section name:        | Content:                         |
|----+----------------------+----------------------------------|
|  0 | settings             | Settings for shell               |
|  1 | node wallet          | Settings for node wallet         |
|  2 | local wallet         | Settings for local wallet        |
|  3 | blockchain           | Blockchain operations            |
|  4 | transaction          | Binary transaction               |
|----+----------------------+----------------------------------|

Type 'help <N>' or 'help <Section name>' to see commands

```
Type:<br>
`help 0` or `help settings` – show help on [settings](#settings) commands <br>
`help 1` or `help node wallet` – show help on [node wallet](#node-wallet) commands (**not recommended** to use this commands as node wallet commands are for blockchain developer purposes only)<br> 
`help 2` or `help local wallet` – show help on [local wallet](#local-wallet) commands<br>
`help 3` or `help blockchain` – show help on [blockchain operations](#blockchain-operations) commands<br>
`help 4` or `help transaction` – show help on [blockchain transactions](#blockchain-transactions) commands<br>

### Settings

* [`shell version`](#shell-version)
* [`shell set block event disable|enable`](#blockchain-event-enable-disable)
* [`shell set show transaction digest disable|enable`](#transaction-digest-enable-disable)
* [`shell settings`](#shell-settings)

#### Shell Version

```
shell version
```
Example output:

```
Blockchain verion   : chaos
Shell version       : 0.31
Git branch          : develop
Git commit hash     : 4427215
Build date          : 2018-11-25
Network lib version : 0.90

```

#### Blockchain event enable/disable

```
shell set block event disable|enable
```
`disable` or `enable` event message when new block is created.

#### Transaction digest enable/disable

```
shell set show transaction digest disable|enable
```
`disable` or `enable` event message when transaction is created.

#### Shell settings

```
shell settings
```

Show status of shell settings.

Example output:

```
New block event is      : disable
Show transaction digest : enable
```

### Node Wallet

**Node wallet commands are intended for developer purposes only**

### Local Wallet

* [`create local wallet <wallet_name> [password <password>]`](#create-local-wallet)
* [`create local wallet from keys <wallet_name> public key <public_key> private key <private_key> [password <password>]`](#create-local-wallet-from-keys)
* [`get local wallet keys <wallet_name> [password <password>]`](#get-local-wallet-keys)
* [`no local wallet <wallet_name> [password <password>]`](#delete-local-wallet)
* [`no password local wallet <wallet_name> password <password>`](#delete-local-wallet-password)
* [`change password local wallet <wallet_name> [old password <password>] [new password <password>]`](#change-password-for-local-wallet)
* [`get local wallet state <wallet_name>`](#get-local-wallet-state)
* [`get local wallet transaction <wallet> count <count>`](#get-local-wallet-transactions)

#### Create local wallet

```
create local wallet <wallet_name> [password <password>]
```
Where:<br>
`<wallet_name>` – wallet name you want to set<br>
`<password>` – wallet password you want to set<br>

Create new local wallet.

#### Create local wallet from keys

```
create local wallet from keys <wallet_name> public key <public_key> private key <private_key> [password <password>]
```
Where:<br>
`<wallet_name>` – wallet name you want to set<br>
`<public_key>` – public key of your existing wallet<br>
`<private_key>` – private key of your existing wallet<br>
`<password>` – wallet password you want to set<br>

#### Get local wallet keys

```
get local wallet keys <wallet_name> [password <password>]
```
Where:<br>
`<wallet_name>` – existing local wallet name<br>
`<password>` – password for the existing local wallet<br>

Shows public and private keys for existing local wallet.

Example output:

```
Private Key: "xxxxxxxxxxxxxxx"
Public Key : "xxxx"

```

#### Delete local wallet

```
no local wallet <wallet_name> [password <password>]
```
Where:<br>
`<wallet_name>` – local wallet name<br>
`<password>` – password for the local wallet<br>

#### Delete local wallet password

```
no password local wallet <wallet_name> password <password>
```
Where:<br>
`<wallet_name>` – local wallet name<br>
`<password>` – password for the local wallet<br>

#### Change password for local wallet

```
change password local wallet <wallet_name> [old password <password>] [new password <password>]
```
Where:<br>
`<wallet_name>` – local wallet name<br>
`old password <password>` – old password for the local wallet<br>
`new password <password>` – password for the local wallet you want to set<br>

#### Get local wallet state

```
get local wallet state <wallet_name>
```
Where:<br>
`<wallet_name>` – local wallet name<br>

Output:

```
Wallet                  : "<your wallet name>" or "<your wallet public key>" 
xdr                     : "<your wallet XDR balance>"
Freeze XDR              : "<amount of XDR locked for node registration>"
mile                    : "<your wallet MILE balance>"
Freeze MILE             : "<amount of MILE locked XDR emission>"
Tags                    : "Node"
Node address            : "your node IP address"
Last transaction id     : "xxxxxxx"
Is transactions exist   : "yes"

``` 
`Freeze XDR`, `Tags`, `Node address` – appear only if you have a registered node.<br>
`Freeze MILE` - appear only if you made emission transaction to issue XDR with MILE. 

#### Get local wallet transactions

```
get local wallet transaction <wallet> count <count>
```
Where:<br>
`<wallet>` – local wallet name<br>
`<count>` – number of transactions that will appear (starting from most recent)<br>

Shows list of transactions made with this local wallet.

Otput:
**????????**

#### Get local wallet list

```
get local wallet list
```
Shows list of local wallets.

Output:

```
# 0:  <wallet 1 name>
# 1:  <wallet 2 name>
# 2:  <wallet 3 name>
```

### Blockchain Operations

#### Blockchain state

```
get blockchain state
```

Example output:

```
Blockchain state
Block count               : "73284"
Last block digest         : "2kdCssVgJk5adv2rVtRuykU8STHdTzbPTCFrMwcLgzcmaGeDr3"
Last block merkle root    : "111111111111111111111111111111115RyRTN"
Transaction count         : "19193"
Node count                : "12"
Local node                : "yes"
Non empty wallet count    : "2043"
Voting transaction count  : "0"
Pending transaction count : "0"
Blockchain state          : "Active"
Consensus round           : "0"
Mile courses              : "1.21"
```
Where:<br> 
`Block count` – number of blocks in blockchain<br>
`Last block digest` – digest of the last block<br>
`Last block merkle root` – **?????**<br>
`Transaction count` – number of transaction in the blockchain<br>
`Node count` – number of active node in the blockchain<br>
`Local node` – **?????**<br>
`Non empty wallet count` – number of wallets in blockchain with nonzero balance<br>
`Voting transaction count` – **?????**<br>
`Pending transaction count` – number of pending transactions<br>
`Blockchain state` – **????? (can be "Active" or "Escort")**<br>
`Consensus round` – **?????**<br>
`Mile courses` – current MILE/XDR rate

### Blockchain Transactions

#### Register node

```
unregister node transaction local|node wallet <wallet_name> [password <password>]
```

#### Unregister node

```
unregister node transaction local|node wallet <wallet_name> [password <password>]
```

#### Emission

```
emission transaction [mile|xdr] local|node <wallet_names> [password <password>]
```

#### Update emission

```
update emission transaction local|node wallet <wallet_name> [password <password>]
```
In case MILE/XDR rate has grown this command will emit additional XDR with your locked MILE in amount of the difference between current MILE/XDR rate and the rate as of your previous emission. 

**Note:** Commission fee for update emission transaction is 0,2% in XDR. The fee is charged even if MILE/XDR rate drops. 

#### Transfer asset 

#### Post token rate

#### Get token rate

### Exit shell

```
exit
```
