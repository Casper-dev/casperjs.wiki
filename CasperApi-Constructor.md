Let's assume you have imported casperapi like
```js
const CasperApi = require('casperapi')
```

Now you can do
```js
const casper = new CasperApi(web3)
```

Let's see what more can be done here
```js
CasperApi(blockchainProvider [, options])
```
#### Parameters
1. `Object` — Blockchain provider, for ethereum this would be `web3` or `web3-eth` (:hammer: neo coming soon). <br />
2. `Object` — Options object.
##### Options
#####$ blockchain
Which blockchain to use, currently only eth is supported.

*type*:    `String` <br />
*default*: `'eth'`

#####$ mode
`'development'`mode runs on the test nodes in casper test network. This works a bit faster and we could pull up some logs if you'll need it. <br />
`'production'` mode will make request to production smart contract and store data on real provider nodes. (this will be happen on testnet before alpha version is launched)

*type*:    `String` <br />
*default*: `'development'`


#### Returns
Casper instance.
You can call `.save`, `.getFile`, `.getLink`, `.delete`


#### Example
```js
const casper = new CasperApi(web3, { mode: 'production' })
```