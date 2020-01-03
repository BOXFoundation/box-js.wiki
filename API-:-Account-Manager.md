[<<< Return API Reference](https://github.com/BOXFoundation/box-js/wiki/API-Reference) 

# Account Manager

## Premise
```js
const accManager = new boxdjs.AccountManager(<acc-list>, <update-func>)
```

## Navigation
* [addToAccList](https://github.com/BOXFoundation/box-js/wiki/API-:-Account-Manager#addtoacclist
)
* [sortAccList](https://github.com/BOXFoundation/box-js/wiki/API-:-Account-Manager#sortacclist)

## Methods

### addToAccList
Add a new account to account-list

#### Parameters
    * crypto-json <
      {
        id: string;
        address: string;
        crypto: {}
      }
    >
    * other-info <object>
#### Returns
    Void
#### Example
```js
await accManager.addToAccList(<crypto-json>, {
      name: 'Little Dog Huang',
      P2PKH: '40b5608b183efc7b1940d09d29cc49c9ebbdaf8fb7d43e0dc079f56025ed6a4b'
    })
```
---
### sortAccList
Sort account-list

#### Parameters
    -
#### Returns
    account-list <object>
---