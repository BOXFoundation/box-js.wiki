[<<< Return API Reference](https://github.com/BOXFoundation/box-js/wiki/API-Reference) 

## Navigation
* [Crypto](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#crypto)
* [Account](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#account)
* [Vin](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#vin)
* [Vout](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#vout)
* [TX](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#tx)
* [UnsignedTx](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#unsignedtx)
* [DetailVin](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#detailvin)
* [DetailVout](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#detailvout)
* [TxDetail](https://github.com/BOXFoundation/box-js/wiki/API-:-Interface#txdetail)

## Interface

### Crypto
Key store: Crypto.

    Crypto {
      id: <string>;
      address: <string>;
      crypto: {
        ciphertext: <string>;
        cipher: <string>;
        cipherparams: {
          iv: <string>;
        };
        mac: <string>;
        kdfparams: {
          salt: <string>;
          dklen: <number>;
          n: <number>;
          r: <number>;
          p: <number>;
        };
      };
    }
---
### Account
Account && Wallet.

    Account {
      cryptoJSON: <Crypto>;
      updateTime: <number>;
      P2PKH: <string>;
      name: <string>;
    }
---
### Vin
Transaction detail: Vin.

    Vin {
      prev_out_point: {
        hash: <string>;
        index: <number>;
      };
      script_sig: <string>;
      sequence?: <number>;
    }
---
### Vout
Transaction detail: Vout.

    Vout {
      script_pub_key: <string>;
      value: <string>;
    }
---
### TX
Transaction detail.

    TX {
        data?;
        lock_time?: <string>;
        magic?: <number>;
        version?: <number>;
        vin: <Vin[]>;
        vout: <Vout[]>;
      }
---
### UnsignedTx
Unsigned Transaction.

    UnsignedTx {
      tx: <TX>;
      rawMsgs: <string[]>;
    }
---
### DetailVin
Transaction detail: Vin.

    DetailVin {
      prev_out_detail: {
        addr: <string>;
        value: <string>;
        script_pub_key: <string>;
        script_disasm: <string>;
        type: <string>;
      };
      script_sig: <string>;
      sequence: <number>;
      prev_out_point: <string>;
    }
---
### DetailVout
Transaction detail: Vout.

    DetailVout {
      addr: <string>;
      value: <string>;
      script_pub_key: <string>;
      script_disasm: <string>;
      type: <string>;
    }
---
### TxDetail
Transaction detail.

    TxDetail {
        version: <number>;
        block_time: <string>;
        block_height: <number>;
        status: <string>;
        detail: {
            hash: <string>;
            vin: <DetailVin[]>;
            vout: <DetailVout[]>;
        };
    }
---