```js
casper.getFile(uuid)
```
Downloads the file from casper network, stores it in memory.

#### Parameters
1. `String` — uuid returned by `casper.save`. 

#### Returns
##### Node
`CasperPromise` that resolves with file's content as a [`Buffer`](https://nodejs.org/docs/latest-v9.x/api/buffer.html).

##### Browser
`CasperPromise` that resolves with file's content as a [`Blob`](https://developer.mozilla.org/en-US/docs/Web/API/Blob).

#### Example
```js
casper.getFile(uuid)
      .on('progress', done => console.log('download progress', done))
      .then(data => { /* do something with the downloaded file */ })
```
See [CasperPromise & Events](/Casper-dev/casperjs/wiki/CasperPromise-&-Events) for more detailed explanation on `.on` and `CasperPromise`.

[More examples](https://github.com/Casper-dev/casperjs/tree/master/examples/node-simple)