[<<< Return API Reference](https://github.com/BOXFoundation/box-js/wiki/API-Reference) 

## Navigation
* [getCurrentBlockHeight](https://github.com/BOXFoundation/box-js/wiki/API-:-Block-&-Node#getcurrentblockheight)
* [getBlockHashByHeight](https://github.com/BOXFoundation/box-js/wiki/API-:-Block-&-Node#getblockhashbyheight)
* [viewBlockDetail](https://github.com/BOXFoundation/box-js/wiki/API-:-Block-&-Node#viewblockdetail)
* [getBlockHeader](https://github.com/BOXFoundation/box-js/wiki/API-:-Block-&-Node#getblockheader)

## Premise
```js
const api = new boxdjs.Api(fetch, Mock.endpoint_dev, 'http')
```

## Methods

### getCurrentBlockHeight
Get current block height.

#### Parameters
    -
#### Returns
    block-height <number>
#### Example
```js
const { height } = await api.getCurrentBlockHeight()
```
---
### getBlockHashByHeight
Get block-hash by block-height.

#### Parameters
    * block-height <number>
#### Returns
    block-hash <string>
#### Example
```js
const { hash } = await api.getBlockHashByHeight(11001)
```
---
### viewBlockDetail
View block-detail by (hash | height).

#### Parameters
    * type <'block_hash' | 'block_height'>
    * value <string | number>
#### Returns
    block-detail <object>
#### Example
```js
await api.viewBlockDetail('block_hash', 'd9984d512645a95899a703b8ba962a8d24f1f5efc9206ec652ede9126b0e58c4')
await api.viewBlockDetail('block_height', 11001)
```
---
### getBlockHeader
Get block-header by (hash | height).

#### Parameters
    * type <'block_hash' | 'block_height'>
    * value <string | number>
#### Returns
    block-header <object>
#### Example
```js
await api.getBlockHeader('block_hash', 'd9984d512645a95899a703b8ba962a8d24f1f5efc9206ec652ede9126b0e58c4')
await api.getBlockHeader('block_height', 11001)
```
---