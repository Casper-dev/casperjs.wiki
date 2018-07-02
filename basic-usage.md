### Basic usage
> This guide would have examples in node js. If you are planning to use casperapi directly form the browser, please read the [readme of this example][playground-example] afterwards. Even though api is almost identical there are some browser specific types and behaviour.


Import web3 and Casper libriraies
```js
const Web3 = require('web3') // or web3-eth
const CasperApi = require('casperapi')
```

Create web3 instance and connect it to casper test network() via http
```js
const web3 = new Web3('http://94.130.182.144:8775')
```

CasperApi needs to be passed blockchain provider directly, as more blockchains would be available soon.
```js
const casper = new CasperApi(web3)
```

```js
const savePromise = casper.save(Buffer.from('My buffer'))
```
The value of `savePromise` is an extended native [Promise][using-promises].

`casper.save` makes requests to smart contract and provider nodes, uploading file on the with highest speed & stablity. `savePromise` would only resolve after the file has been fully uploaded.

```js
savePromise
  .then(uuid => casper.getFile(uuid))
  .then(file => console.log(file.toString()))
```
Let's break down this one:

`savePromise` resolves with `uuid`: file's unique identifier in casper network.
You'll use it to fetch, modifiy and delete the file.

Then we use [`casper.getFile`](#casper.getFile) that fetches the file as [`Buffer`][node-buffer] and returns it.

[playground-example]: (/Casper-dev/casperjs/wiki/examples)
[using-promises]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises
[node-buffer]: https://nodejs.org/docs/latest-v9.x/api/buffer.html