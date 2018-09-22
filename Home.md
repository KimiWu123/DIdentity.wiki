# Digital Identiry

### Registration
Three elements are necessary for registration, 
 - A unique ID (explain later)
 - User’s public address 
 - Encrypted personal data (explain later)

#### Unique ID (UID) 
This UID is user’s digital ID in the blockchain. It’s hashed by `user’s ID number`, `birthday`, `the country of birth` and `user's signature` (like user's name or password to prevent that UID is easy to be guessed). 

#### User’s public address
It’s just user’s  public address. 

#### Encrypted Person Data
Personal data includes name, ID number, birthday, home address ...etc. Applications can define what kinds of data should put in. However, if users put all the information in the blockchain directly, it would cost a lot. So, it’s better to put personal data in other storage solutions like IPFS, AWS S3 ...etc. If so, just a link send to blockchain and it would save a lot.
<br><br>
### Grant (Data Authorization)
Here, I use NuCypher to re-encrypt users’ data in case of touching user’s original, plain data. This diagram shows how this happens. 

[[https://github.com/KimiWu123/DIdentity/tree/master/images/NuCypher-rekey.jpg|ALT octocat]]
![image2](/images/NuCypher-rekey.png)
![](https://github.com/KimiWu123/DIdentity/blob/master/images/NuCypher-rekey.png)

**sk** means private key
**pk** means public key
**rkA→e** means rekey from A to e. Files encrypted by A means only A could decrypt them. If those files are  re-encrypted by **rkA→e**, it means e could decrypt these files.
The process would be 
1. A generates a random key ske
2. **skA** and pke to generate **rkA→e** and then re-encrypt data
3. Encrypted ske with **pkB** to generate **sk′e** (ie. using B’s public key to encrypt the random private key)
4. B uses **skB** to decrypt sk′e to get **ske**.  (ie. B uses his private key to decrypt **sk′e** and then get the random private key)
5. B can use ske to decrypt those data in step2

**rkA→e** could be published, it can’t be reverted to any private keys and using this rekey to re-encrypt any data encrypted by A only the ones who own **ske** could decrypt them.
**sk′e** could be published. It only can be decrypted by **pkB**.
**ske** can `NOT` be published. It’s the key to decrypt re-encrypted files. **Careful!**

You can check [NuCypher white paper](https://www.nucypher.com/whitepapers/english.pdf) for more details. In implementation, you need to generate sk′e and pass to smart contract. Here is the function declaration, 
```
function grantTo(address _to, uint _expiration, bytes32 _encryptedRandomKey)
```
Parameter `encryptedRandomKey` is the **sk′e**.

<br><br>
### FORMAT
#### Registration
##### UID 
is hashed by  users’ information. Here, user’s information is in JSon format and using `keccak256` as hash function. Here are field definitions
###### id
 - Every country’s ID number
###### bDay
 - Birthday
 Format is `YYYY-MM-DD`
###### bCountry
 - Country of birth
 It follows [ISO3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) 
###### sign
 - An arbitrary string inputted by users
##### Example
```
{
    “id”:”A123456789”, 
    “bDay”:”1970-01-01”, 
    “bCountry”:”TW”,
    “sign”:”KIMI”
}
```
##### Remark
Serialize JSon (Be Careful. Any spaces should be removed) before hashing
```
keccak256(“{“ID”:”A123456789”,“BDay”:”1970-01-01”,“BCountry”:”TW”,“Sign”:”KIMI”}”)
```
<br>

#####  Personal data 
is better to encrypt before upload to internet/blockchain. Even content are only links. Here is the basic format for reference,

###### type
How to to store data,
 - `raw`: raw personal data is in data field
 - `lnk`: data is stored in other accessible place
###### data
It depends which type you select
 - For `lnk`
	 - **solution** : `ipfs`, `s3` 
	 - **url** : file url
	 - **hash** : file hash for verification
 - For `raw`
	Totally depends on application design.

Here is a sample with type `lnk`, 
```
{
    “type”: “lnk”, 
    “data”: {
        “solution”:”ipfs”
        “url”: “https://ipfs.io/ipfs/Qmaisz6NMhDB51cCvNWa1GMS7LU1pAxdF4Ld6Ft9kZEP2a”
        “hash”:”0xabce...”
    }
}
```