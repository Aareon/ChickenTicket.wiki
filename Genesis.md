# Genesis
A genesis block is created by completing the following;
* Creating a timestamp for the genesis transaction
* Creating a transaction w/ the following example JSON
```
{
  "height": 1,
  "timestamp": `int(time.time() * 10000000)`,
  "address": "genesis",
  "recipient": `recipient`,
  "amount": 100000000,
  "openfield": "genesis"
}
```
_(See below for field descriptions)_
* Hashing the transaction JSON string with "Chicken"
* Creating a signing key from a private key
* Creating a signature from the signing key and the hashed transaction
* Encoding the signature with Base64
* Creating a "Chicken" hash by with a string-tuple of the timestamp and transaction, ex;
```
tx_hash = chicken_hash(str(timestamp) + str(json.dumps(transaction, sort_keys=True)))
```
* TBD

### Transaction JSON field descriptions
> Height: Block height the transaction belongs to  
 Timestamp: Time of transaction  
 Address: Senders address  
 Recipient: Address where the transaction amount will be sent  
 Amount: Amount to be sent  
 Openfield: Additional information to be used by the recipient (to be left blank if nothing else is needed)


