[<<< Return API Reference](https://github.com/BOXFoundation/box-js/wiki/API-Reference) 

## Navigation
* [signTxByPrivKey](https://github.com/BOXFoundation/box-js/wiki/API-:-Feature#signtxbyprivkey)
* [signTxByCrypto](https://github.com/BOXFoundation/box-js/wiki/API-:-Feature#signtxbycrypto)
* [makeBoxTxByCryptoUseBoxd](https://github.com/BOXFoundation/box-js/wiki/API-:-Feature#makeboxtxbycryptouseboxd)
* [makeBoxTxByCrypto](https://github.com/BOXFoundation/box-js/wiki/API-:-Feature#makeboxtxbycrypto)
* [makeSplitTxByCrypto](https://github.com/BOXFoundation/box-js/wiki/API-:-Feature#makesplittxbycrypto)
* [issueTokenByCrypto](https://github.com/BOXFoundation/box-js/wiki/API-:-Feature#issuetokenbycrypto)
* [makeTokenTxByCrypto](https://github.com/BOXFoundation/box-js/wiki/API-:-Feature#maketokentxbycrypto)
* [makeContractTxByPrivKey](https://github.com/BOXFoundation/box-js/wiki/API-:-Feature#makecontracttxbyprivkey)
* [makeContractTxByCrypto](https://github.com/BOXFoundation/box-js/wiki/API-:-Feature#makecontracttxbycrypto)
* [callContract](https://github.com/BOXFoundation/box-js/wiki/API-:-Feature#callcontract)

## Premise
```js
const api = new boxdjs.Api(fetch, <http://xxx>, 'http')
boxdjs.Contract.setProvider('http://xxx', from, privateKey)
```

## Methods

### signTxByPrivKey
Sign transaction by private-key.

#### Parameters
unsigned-transaction: [UnsignedTx](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#unsignedtx)  
private-key-hex: \<string\>
#### Returns
    signed-transaction
---

### signTxByCrypto
Sign transaction by crypto.json.

#### Parameters
```ts
* SignedTxByCryptoReq {
  unsignedTx: [UnsignedTx](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#unsignedtx)
  crypto: [Crypto](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#crypto)
  pwd: <string>
}
```
---

### makeBoxTxByCryptoUseBoxd
Make BOX transaction by crypto.json [Backend Serialization].

#### Parameters
```ts
* MakeBoxTxByCryptoReq 
{
  tx: {
    from: <string>
    to: <string[]>
    amounts: <number[]>
  }
  crypto: [Crypto](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#crypto)
  pwd: <string>
}
```
#### Returns
```ts
hash: <string>
```
---

### makeBoxTxByCrypto
Make BOX transaction by crypto.json [Local Serialization].

#### Parameters
```ts
* MakeBoxTxByCryptoReq 
{
  tx: {
    from: <string>
    to: <string[]>
    amounts: <number[]>
  }
  crypto: [Crypto](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#crypto)
  pwd: <string>
}
```
#### Returns
```ts
hash: <string>
```
---

### makeSplitTxByCrypto
Make split transaction by crypto.json.

#### Parameters
```ts
* MakeSplitTxByCryptoReq 
{
  tx: {
    from: <string>
    addrs: <string[]>
    weights: <number[]>
  }
  crypto: [Crypto](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#crypto)
  pwd: <string>
}
```
#### Returns
```ts
splitAddr: <string>
hash: <string>
```
---

### issueTokenByCrypto
Issue token by crypto.json.

#### Parameters
```ts
* IssueTokenByCryptoReq 
{
  tx: {
  issuer: <string>;
  owner: <string>;
  tag: {
      decimal: <number>;
      name: <string>;
      supply: <number>;
      symbol: <string>;
    };
  }
  crypto: [Crypto](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#crypto)
  pwd: <string>
}
```
#### Returns
```ts
hash: <string>
```
---

### makeTokenTxByCrypto
Make token transaction by crypto.json.

#### Parameters
```ts
* MakeTokenTxByCryptoReq 
{
  tx: {
    amounts: <number[]>;
    from: <string>;
    to: <string[]>;
    token_hash: <string>;
    token_index: <number>;
  }
  crypto: [Crypto](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#crypto)
  pwd: <string>
}
```
#### Returns
```ts
hash: <string>
```
---

### makeContractTxByPrivKey
Make contract transaction by private_key.

#### Parameters
```ts
* OriginalContractReq 
{
  tx: {
    from: <string>;
    to: <string>;
    amount: <number>;
    gasLimit: <number>;
    nonce: <number>;
    isDeploy: <boolean>;
    data: <string>;
  }
  crypto: [Crypto](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#crypto)
  pwd: <string>
}
```
#### Returns
```ts
hash: <string>
contractAddr: <string>
```
---

### makeContractTxByCrypto
Make contract transaction by crypto.json.

#### Parameters
```ts
* ContractTxByCryptoReq 
{
  tx: {
    from: <string>;
    to: <string>;
    amount: <number>;
    gasLimit: <number>;
    nonce: <number>;
    isDeploy: <boolean>;
    data: <string>;
  }
  crypto: [Crypto](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#crypto)
  pwd: <string>
}
```
#### Returns
```ts
hash: <string>
contractAddr: <string>
```
---

### callContract
Call Contract.

#### Parameters
```ts
* CallContractReq 
{
  from: <string>;
  to: <string>;
  data: <string>;
  height: <number>;
  timeout: <number>;
}
```
#### Returns
```ts
output: <string>
```
---