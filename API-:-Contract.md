[<<< Return API Reference](https://github.com/BOXFoundation/box-js/wiki/API-Reference) 

## Navigation
* [faucet](https://github.com/BOXFoundation/box-js/wiki/API-:-Transaction#faucet)
* [getBalance](https://github.com/BOXFoundation/box-js/wiki/API-:-Transaction#getbalance)
* [getBalances](https://github.com/BOXFoundation/box-js/wiki/API-:-Transaction#getbalances)
* [makeUnsignedBOXTx](https://github.com/BOXFoundation/box-js/wiki/API-:-Transaction#makeunsignedboxtx)
* [fetchUtxos](https://github.com/BOXFoundation/box-js/wiki/API-:-Transaction#fetchutxos)
* [createRawTx](https://github.com/BOXFoundation/box-js/wiki/API-:-Transaction#createrawtx)

## Premise
```js
boxdjs.Contract.setProvider(url, src, Mock.privatekey_4)
```

## Methods

### makeUnsignedContractTx
Make unsigned contract transaction.

#### Parameters
    * OriginalContractReq <
      {
        from: <string>;
        to: <string>;
        amount: <number>;
        gasLimit: <number>;
        nonce: <number>;
        isDeploy: <boolean>;
        data: <string>;
      }
    >
#### Returns
    UnsignedContractTx <
        {
          tx: {
                data?;
                lock_time?: <string>;
                magic?: <number>;
                version?: <number>;
                vin: <Vin[]>;
                vout: <Vout[]>;
        };
        rawMsgs;
        contract_addr: <string>;
      }
    >
---
### callContract
Call contract.

#### Parameters
    * CallContractReq <
      {
        from: <string>;
        to: <string>;
        data: <string>;
        height: <number>;
        timeout: <number>;
      }
    >
#### Returns
    CallContractResp <
      {
        output: <string>;
      }
    >
---
### getLogs
Get contract logs.

#### Parameters
    * GetLogsReq <
      {
        hash?: <string>;
        from: <number>;
        to: <number>;
        addresses: <string[]>;
        topics;
      }
    >
#### Returns
    interface: LogDetail <
      {
        address: <Buffer>;
        topics: <Buffer[]>;
        data: <Buffer>;
        block_number: <number>;
        tx_hash: <Buffer>;
        tx_index: <number>;
        block_hash: <Buffer>;
        index: <number>;
        removed: <boolean>;
      }    
    >

    returns: GetLogsResp <LogDetail[]>
---