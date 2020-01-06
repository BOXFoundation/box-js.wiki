[<<< Return API Reference](https://github.com/BOXFoundation/box-js/wiki/API-Reference) 

## Navigation
* [makeUnsignedSplitAddrTx](https://github.com/BOXFoundation/box-js/wiki/API-:-Split-Contract#makeunsignedsplitaddrtx)

## Methods

### makeUnsignedSplitAddrTx
Make unsigned split-contract transaction.

#### Parameters
    * SplitAddrTxReq <
      {
        from: <string>;
        addrs: <string[]>;
        weights: <number[]>;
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
        splitAddr: <string>;
      }
    >
---